# Documentation

## How to use

1. First, you need to add an interface into UoW Pattern, like ILogging with 2 functions:
SyncObjectPreCommit(DbContext context) and SyncObjectPostCommit(DbContext context).
`     

         public interface ILogging
         {
         void SyncObjectPreCommit(DbContext context);
         void SyncObjectPostCommit(DbContext context);
         }

- In your UoW implement, you will inject an ILogging object.

2. Your UoW'll be easy to attach if following like my pattern: UoW'll control it's ObjectState that's defined by user's code. When UoWContext.SaveChanges(), UoW will sync its state between EF ObjectState and call EF's SaveChanges(), after that, it re-sync again to change all EntityState to Unchange.
- Call ILogging.SyncObjectPreCommit(..) after you Sync your ObjectState and before SaveChanges().
- Call ILogging.SyncObjectPostCommit(..) before you Sync your ObjectState and after SaveChanges().

3. Add UoW pattern reference into FrameLog.
4. Set Logger class in the root of FrameLog is an implementation of ILogging above.