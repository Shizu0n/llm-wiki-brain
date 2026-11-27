# Study notes: logical clocks (fictional, written by Ana)

Wall clocks on different machines drift, so they cannot order events across machines on their own.
A Lamport clock is a counter: increment it before each local event, send it with every message, and on receipt
set it to the maximum of the local and received values plus one.
If event A happened before event B, then the clock of A is smaller than the clock of B, but the converse does not hold.
Vector clocks keep one counter per process and can tell concurrent events apart, at the cost of size.
