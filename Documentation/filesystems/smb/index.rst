===============================
CIFS
===============================

A caught signal can interrupt a blocking SMB2/3 byte-range lock acquisition,
including when a different client holds the range.  The client asks the server to cancel the
outstanding LOCK and waits for its final reply.  If the grant wins the race,
the system call succeeds and the application owns the lock.  If cancellation
wins, normal system call interruption and restart rules apply.  A signal is
not a hard deadline when the server or connection is unresponsive.

.. toctree::
   :maxdepth: 1

   ksmbd
   cifsroot

Multiple SMB clients writing one file
=====================================

On strict-cache or uncached SMB2/3 mounts, an uncached append without a write
lease queries EOF on the open server handle before sending an offset-based
write.  Applications on different mounts must still serialize their appends:
another writer can extend or truncate the file between the query and write.
Applications needing nonblocking I/O must handle ``EAGAIN`` when this query
would be necessary.

SMB byte-range unlocks refer to whole recorded ranges.  A request that would
split a recorded range, or convert an overlapping record lock on the same
handle from exclusive to shared (or vice versa), can return ``EOPNOTSUPP``.
This does not release the original range.  Unlock followed by relock is not
an atomic conversion.

If an SMB2/3 server refuses rename with replacement, the client returns the
error rather than unlinking the destination and retrying.  An ``O_PATH``
reference does not by itself retain a server data handle: reopening the old
object after replacement may return ``ESTALE``.  Opening the current name
instead is not equivalent.
