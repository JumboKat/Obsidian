The **iteration interval (II)** is the amount of clock cycles between the starts of two loop iterations. II = 1 means a new iteration every cycle, II = 2 means a new iteration every two cycles, etc. Two factors can force an II > 1:
- A dependence: the next iteration needs the result of a previous one.
- Too few ports: there are more values than reads ports can accommodate within one cycle.