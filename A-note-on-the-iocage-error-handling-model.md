» [[Home]]

The Python iocage, in its first instance, seems to be using a procedural error model.  

The preconditions for `iocage stop` seem to be that every action it wishes to take will complete without raising an exception.  

The postcondition for `iocage stop` is that the preconditions were satisfied, and the jail is delivered into a coherent stopped state _OR_ that the preconditions were not met, and the resulting jail state is undefined.  

## Robustness

Postel's robustness principle states: "Be conservative in what you do, be liberal in what you accept from others."

Middleware, such as iocage, is often unreasonably challenged to live up to this ideal.  Where would liberalism end?  What would conservatism even look like?  

However, even a program such as iocage has a few hard and fast concepts, such as 'stopped' and 'started' where Postel's law is appropriate.  In my view, `iocage stop` really should do everything conceivable to achieve a coherent 'stopped' state, even if the operations are unorthodox, such as invoking `zfs unmount` after `jail unmount` mysteriously fails.  

The downside with strong Postel is that the unorthodox steps can end up confounding efforts to debug the underlying problem.  

## A semantic fork

My instinct here would be to rename the existing `iocage stop` as `iocage halt` (retaining the existing here's-the-exact-mess-you're-in-now fragile error handling), while rewriting `iocage stop` to have strong Postel semantics (likewise renaming `iocage start` to `iocage boot`). 

`iocage boot` and `iocage halt` would continue to Python stack dump at first anomaly. 

`iocage stop` would grind away at its mission in the face of all adversary. 

`iocage start`, if unable to fully start the jail, would attempt to clean up after itself by invoking `iocage stop`.  

The postcondition for start/stop would then become: the jail is either in a coherent started or stopped state, _OR_ the jail is muddled, and iocage knows of no way yet untried to move either forward or backwards towards coherence. 

## Going all the way

I would even consider having an `iocage stop` that partially stops a jail and then becomes stuck call `iocage start` to put the jail back to the fully started condition, if possible. 

One might then elect to distinguish the incoherent states 'semi-started' and 'semi-stopped' (muddled, with the jail left in the running/not running status, respectively).  

### Goal seeking

If one then thinks of `iocage stop` as goal seeking, it's priorities could be as follows: full-stop, full-start, semi-stop, semi-start. 

One might then want an additional command, `iocage desist <jail>` with the goal priorities: full-stop, semi-stop, full-start, semi-start. 

But even that might not satisfy all comers, leading to `iocage desist -f <jail>` with the goal priorities: full-stop, semi-stop, semi-start, full-start. 

Note that with both forms of `desist`, an incoherent state is prioritized above a coherent state (with the second form for the situations where the coherent started state is the last thing in the world you actually want—coherent, but rapidly gathering itself a botnet of doom).  

## Retreating to third base

Somewhere in this meditation—almost certainly _before_ "botnet of doom"—I crossed the line into satire. Probably. I'm pretty sure. 
