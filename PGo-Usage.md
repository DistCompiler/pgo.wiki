This page shows how to use PGo. For a description of Modular PlusCal, see [Modular PlusCal page](https://github.com/UBC-NSS/pgo/wiki/Modular-PlusCal).

# How to install PGo

1) Install [Go](https://golang.org/) toolings (at least version 1.8; newer versions are supported).
2) Install a Java runtime environment (version 8 or 9), e.g. OpenJDK 8.
3) Get the latest [TLA+ toolbox](https://github.com/tlaplus/tlaplus/releases/latest) by downloading and extracting the appropriate zip file beginning with `TLAToolbox`.
4) Get the latest [PGo release](https://github.com/UBC-NSS/pgo/releases/latest) by downloading the jar file.

# How to run PGo

Run PGo with the following command, replacing `/path/to/pgo.jar` with the path to PGo jar file downloaded earlier, and `/path/to/spec.tla` with the correct path to the specification file.

```bash
java -jar /path/to/pgo.jar -m /path/to/spec.tla
```

To see supported command line arguments, use the following command, replacing `/path/to/pgo.jar` with the path to PGo jar file downloaded earlier.

```bash
java -jar /path/to/pgo.jar --help
```

For example specifications, see [PGo's examples](https://github.com/UBC-NSS/pgo/tree/master/examples/mpcal).

# Example verification workflow
In this section, we'll go over how to verify a load balancer. We'll get PGo's example load balancer specification, compile it to PlusCal using PGo, compile the resulting PlusCal to TLA+ using the TLA+ toolbox, and then verify some invariants and properties of the specification in the toolbox.

#### 1) Download PGo's example [load balancer specification](https://github.com/UBC-NSS/pgo/blob/v0.1.4/examples/mpcal/load_balancer.tla).
#### 2) Compile the specification to PlusCal (output in the same file) using PGo with the following command, replacing the example paths with appropriate paths.
```bash
java -jar /path/to/pgo.jar -m /path/to/load_balancer.tla
```
![Running PGo](https://user-images.githubusercontent.com/705015/52150702-a6776a00-2625-11e9-9ce5-b7f23bd4f6f9.png)
#### 3) Open the load balancer specification in the TLA+ toolbox (by going to File > Open Spec > Add New Spec... > Browse...).
![Add New Spec...](https://user-images.githubusercontent.com/705015/52151022-8a27fd00-2626-11e9-9e1d-54f1f02d59e7.png)
![Browse](https://user-images.githubusercontent.com/705015/52151023-8a27fd00-2626-11e9-86b2-1aed9a373e76.png)
#### 4) Press `Ctrl-t` to compile PlusCal to TLA+ (output in the same file).
#### 5) On the left pane, right click on models, select New Models..., and name the new model. The created model is opened on the right pane.
![new-model](https://user-images.githubusercontent.com/705015/52151135-e68b1c80-2626-11e9-8484-df477a64049a.png)
![new-model-dialog](https://user-images.githubusercontent.com/705015/52151136-e68b1c80-2626-11e9-8023-0a1723ac2255.png)
#### 6) In What is the model? on the lower right side, double click on each item and fill in the following values.
|   Item      | Value |
| ----------- | ----- |
| GET_PAGE    |     1 |
| NUM_CLIENTS |     1 |
| NUM_SERVERS |     1 |
| BUFFER_SIZE |     1 |
| WEB_PAGE    |     1 |

You can vary the values as you see fit.

![Value filling](https://user-images.githubusercontent.com/705015/52151231-3a960100-2627-11e9-97a7-dcec5e0a46df.png)

![What is the model?](https://user-images.githubusercontent.com/705015/52151232-3a960100-2627-11e9-8348-0ac3720e77cd.png)
#### 7) Scroll down and expand out Invariants and Properties on the lower left side.
![What to check?](https://user-images.githubusercontent.com/705015/52151300-7af57f00-2627-11e9-8c28-3c532cf8b4ec.png)
#### 8) In Invariants, click Add, type in BuffersOk, and click Finish.
BuffersOk (found on [line 501](https://github.com/UBC-NSS/pgo/blob/master/examples/mpcal/load_balancer.tla#L501)) states that the buffer must not underflow nor overflow.

![Invariants](https://user-images.githubusercontent.com/705015/52151371-ba23d000-2627-11e9-96d6-c1c6b76548c1.png)
#### 9) In Properties, click Add, type in ClientsOk, and click Finish.
ClientsOk (found on [line 515](https://github.com/UBC-NSS/pgo/blob/master/examples/mpcal/load_balancer.tla#L515)) states that the client requesting a web page eventually receives that web page.
![Properties](https://user-images.githubusercontent.com/705015/52151407-e2133380-2627-11e9-9316-33fbafd5731e.png)

What to check? should now look like the following.

![What to check?](https://user-images.githubusercontent.com/705015/52151466-0cfd8780-2628-11e9-8904-c4cabfee8bf8.png)
#### 10) Click Run TLC on the model. (the green circle with a white triangle that looks like a play button)
![Run TLC on the model.](https://user-images.githubusercontent.com/705015/52151964-9e212e00-2629-11e9-88e4-17a0d2211dd9.png)

Below is an example output.

![Results](https://user-images.githubusercontent.com/705015/52152106-14259500-262a-11e9-8290-2dde51a9c9f8.png)

The output shows that TLC ran for 6 seconds in breath-first search mode. It found 3033 states, out of which 1274 states are distinct (visited states are not rechecked). The specification satisfies the invariant `BuffersOk` and property `ClientsOk` so TLC output `No errors`.

# Example invariant violation
In this section, we'll modify the example load balancer to see an example violation of desired invariant BuffersOk.

#### 1) Open the load balancer specification in the TLA+ toolbox.
#### 2) Comment out [line 234](https://github.com/UBC-NSS/pgo/blob/master/examples/mpcal/load_balancer.tla#L234), which instructs the client to wait until the buffer is not full before sending a message. Press `Ctrl-s` to save.
![Comment](https://user-images.githubusercontent.com/705015/52153114-9bc0d300-262d-11e9-90ac-4ad6f727d3f7.png)
#### 3) Recompile the file using PGo.
![Running PGo](https://user-images.githubusercontent.com/705015/52150702-a6776a00-2625-11e9-9ce5-b7f23bd4f6f9.png)
#### 4) Reload the file when asked to do so in the toolbox.
![Reload](https://user-images.githubusercontent.com/705015/52153289-4cc76d80-262e-11e9-82af-5bc8a90aa59b.png)
#### 5) Press `Ctrl-t` to recompile to TLA+.
#### 6) Open the created model and run it.
![Run TLC on the model.](https://user-images.githubusercontent.com/705015/52151964-9e212e00-2629-11e9-88e4-17a0d2211dd9.png)

TLC shows that invariant BuffersOk is violated.

![Violation](https://user-images.githubusercontent.com/705015/52153400-c1021100-262e-11e9-887f-5d7d69fc8296.png)

The Error-Trace pane shows how BuffersOk is violated. In this case, the client sent two messages to the server, which overflows the network buffer of size one.

![Error-Trace](https://user-images.githubusercontent.com/705015/52153627-9d8b9600-262f-11e9-843d-8a808378ebaf.png)