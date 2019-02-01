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

To see supported command line arguments, use the following command, replacing `pgo-v0.1.1.jar` with the path to PGo jar file downloaded earlier.

```bash
java -jar /path/to/pgo.jar --help
```

For example specifications, see [PGo's examples](https://github.com/UBC-NSS/pgo/tree/master/examples/mpcal).

# Example verification workflow

1) Download PGo's example [load balancer specification](https://github.com/UBC-NSS/pgo/blob/master/examples/mpcal/load_balancer.tla).
2) Compile the specification to PlusCal (output in the same file) using PGo with the following command, replacing the example paths with appropriate paths.

    java -jar /path/to/pgo.jar -m /path/to/load_balancer.tla

3) Open the load balancer specification in the TLA+ toolbox (by going to File > Open Spec > Add New Spec... > Browse...).
4) Press `Ctrl-t` to compile PlusCal to TLA+ (output in the same file).
5) On the left pane, right click on models, select New Models..., and name the new model. The created model is opened on the right pane.
6) In What is the model? on the lower right side, double click on each item and fill in the following values.

   |   Item      | Value |
   | ----------- | ----- |
   | GET_PAGE    |     1 |
   | NUM_CLIENTS |     1 |
   | NUM_SERVERS |     1 |
   | BUFFER_SIZE |     1 |
   | WEB_PAGE    |     1 |

   You can vary the values as you see fit.
7) Scroll down and expand out Invariants and Properties on the lower left side.
8) In Invariants, click Add, type in BuffersOk, and click Finish.
9) In Properties, click Add, type in ClientsOk, and click Finish.

# What Modular PlusCal is

See [Modular PlusCal page](https://github.com/UBC-NSS/pgo/wiki/Modular-PlusCal) for a description of Modular PlusCal.