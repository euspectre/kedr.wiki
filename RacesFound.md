# Races Found

Here are some of the races found by **KernelStrider**. Unless stated otherwise, **RaceHound** tool confirmed that these races did actually happen. 

| **Driver** | **Kernel** | **Summary** | **Reported to** | **Status and Notes** |
|:-----------|:-----------|:------------|:----------|:----------------|:-----------|
| e1000 | 3.10.10    | .probe() VS .ndo_open() | [e1000-devel mailing list](http://permalink.gmane.org/gmane.linux.drivers.e1000.devel/12358) | Unconfirmed |
| e1000 | 3.10.10    | NAPI poll() VS .ndo_start_xmit(), 6 races | [e1000-devel mailing list](http://sourceforge.net/mailarchive/message.php?msg_id=31452821) | Unconfirmed |
| r8169 | 3.10.13    | .probe() VS .ndo_open() |                 | Probably not critical: in the worst case, stale data will be output to the log and that's all |
| e1000e | 3.10.27    | down() VS NAPI poll() | [e1000 bug tracker #401](http://sourceforge.net/p/e1000/bugs/401/) | Not confirmed by RaceHound yet.<br/> Not confirmed by the developers yet. |