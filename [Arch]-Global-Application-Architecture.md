With one master and mutiple agents:
```               
                              +------------+
                              |   Master   |
                              +-----+------+
                                    |
       +----------------------------+-----------------------------------------------+
       |                                                                            |
       |                                                                            |
       |                                                                            |
       |              +-----------------------+                                     |
       |              | First Endpoint of the |                                     |
       |        +---->+   System Under Test   |                                     V
       V        |     +-----------------------+  +-----------------------+     +-----------+
 +-----------+  |                                | Third Endpoint of the +<----+   Agent   |
 |   Agent   +--+                                |   System Under Test   |     +-----------+
 +-----+-----+  |     +-----------------------+  +-----------------------+
       |        +---->+ Second Endpoint of the|
       |              |   System Under Test   |
       |              +-----------------------+
       |
       |
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - Network isolation
       |
       |
       |
       |
       |
       V
 +-----------+             +-----------------------+
 |   Agent   +------------>+ Fourth Endpoint of the|
 +-----------+             |   System Under Test   |
                           +-----------------------+
```

> Edited with http://asciiflow.com/