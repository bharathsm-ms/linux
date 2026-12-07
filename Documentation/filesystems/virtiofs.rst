.. SPDX-License-Identifier: GPL-2.0

.. _virtiofs_index:

===================================================
virtiofs: virtio-fs host<->guest shared file system
===================================================

- Copyright (C) 2019 Red Hat, Inc.

Introduction
============
The virtiofs file system for Linux implements a driver for the paravirtualized
VIRTIO "virtio-fs" device for guest<->host file system sharing.  It allows a
guest to mount a directory that has been exported on the host.

Guests often require access to files residing on the host or remote systems.
Use cases include making files available to new guests during installation,
booting from a root file system located on the host, persistent storage for
stateless or ephemeral guests, and sharing a directory between guests.

Although it is possible to use existing network file systems for some of these
tasks, they require configuration steps that are hard to automate and they
expose the storage network to the guest.  The virtio-fs device was designed to
solve these problems by providing file system access without networking.

Furthermore the virtio-fs device takes advantage of the co-location of the
guest and host to increase performance and provide semantics that are not
possible with network file systems.

Usage
=====
Mount file system with tag ``myfs`` on ``/mnt``:

.. code-block:: sh

  guest# mount -t virtiofs myfs /mnt

Please see https://virtio-fs.gitlab.io/ for details on how to configure QEMU
and the virtiofsd daemon.

Mount options
-------------

virtiofs supports general VFS mount options, for example, remount,
ro, rw, context, etc. It also supports FUSE mount options.

atime behavior
^^^^^^^^^^^^^^

The atime-related mount options, for example, noatime, strictatime,
are ignored. The atime behavior for virtiofs is the same as the
underlying filesystem of the directory that has been exported
on the host.

Internals
=========
Since the virtio-fs device uses the FUSE protocol for file system requests, the
virtiofs file system for Linux is integrated closely with the FUSE file system
client.  The guest acts as the FUSE client while the host acts as the FUSE
server.  The /dev/fuse interface between the kernel and userspace is replaced
with the virtio-fs device interface.

FUSE requests are placed into a virtqueue and processed by the host.  The
response portion of the buffer is filled in by the host and the guest handles
the request completion.

Mapping /dev/fuse to virtqueues requires solving differences in semantics
between /dev/fuse and virtqueues.  Each time the /dev/fuse device is read, the
FUSE client may choose which request to transfer, making it possible to
prioritize certain requests over others.  Virtqueues have queue semantics and
it is not possible to change the order of requests that have been enqueued.
This is especially important if the virtqueue becomes full since it is then
impossible to add high priority requests.  In order to address this difference,
the virtio-fs device uses a "hiprio" virtqueue specifically for requests that
have priority over normal requests.

Experimental deferred POSIX locks
---------------------------------

With ``VIRTIO_FS_F_NOTIFICATION`` (feature bit 0), queue 0 is hiprio,
queue 1 receives notifications, and request queues start at 2. This
driver supports a negotiated ``notify_buf_size`` of 32 bytes. Without
the feature, request queues start at 1 and locking is unchanged.

For remote, traditional POSIX ``FUSE_SETLKW`` acquisitions the guest
sets ``FUSE_LK_NOTIFY`` (``lk_flags`` bit 31). A normal initial reply
is authoritative, including immediate success. Only ``-EINPROGRESS``
for such a request commits the server to delivering one final event.
The guest registers the original unique before publishing the request,
and releases the request descriptors on the initial reply, so a queue
full of blocked lock waiters cannot prevent an unlock.

A final event is a native-endian ``fuse_out_header`` with length 32,
error ``0x40000001`` and unique zero, followed by
``struct fuse_notify_lock_complete``. The payload identifies the original
request, with status zero for a grant or a negative errno for failure,
and zero padding. Arrival before the initial reply is supported. A
signal before or after a deferred acknowledgement sends one no-reply
``FUSE_INTERRUPT`` on hiprio unless a final outcome is already available.
The interrupt's used length is zero: only the lock notification decides
whether grant or cancellation won. On disconnect, remaining waits abort.

BSD flock does not opt in. Negotiated mounts mark OFD lock operations
with bit 30 to distinguish their owner semantics, but never defer them.
Neither private flag is used on generic FUSE mounts. This private
extension targets a cooperating host backend; it does not migrate lock
state. Like the `2021 proposal
<https://lore.kernel.org/linux-fsdevel/20210930143850.1188628-1-vgoyal@redhat.com/>`_,
it releases request descriptors early; unlike that proposal it uses a
private completion code, explicit per-request opt-in, and cancellation.

Loss of the vhost-user session is terminal: the cooperating VMM asserts
``DEVICE_NEEDS_RESET`` and raises a configuration interrupt. The driver
removes the device from mount lookup, aborts its FUSE connection and lock
waiters, resets the transport before releasing outstanding buffers, and
does not reuse the queues. Recovery requires device replacement and a new
mount. No locks are reclaimed automatically.

Experimental direct-I/O append position
---------------------------------------

Virtiofs guests offer the private ``FUSE_VIRTIO_APPEND_POS`` bit (62) in
FUSE_INIT. When the server echoes it, a direct-I/O append sets
``FUSE_WRITE_APPEND_POS`` (write_flags bit 31) and expects an additional
native-endian u64 after ``fuse_write_out``: the end position of that host
write, not the current file size. The guest uses it for the caller's file
position. Cached writes and old peers retain the standard reply. A large
append can return short at the transport limit rather than interleave parts
of a single successful write with another writer. No notification queue or
host kernel change is required. This is not an upstream FUSE ABI.
