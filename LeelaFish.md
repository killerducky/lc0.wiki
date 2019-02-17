LeelaFish is a modified version of the Lc0 engine that gets help from an outside (auxiliary) engine. Leela uses the AuxEngine's PV to boost the Policy of those moves. Otherwise Leela's search runs the same as before, including all position evaluations.

Download latest [release](https://github.com/killerducky/lc0/releases)

`--auxengine-path` is required, `--auxengine-options` is recommended to increase hash size. Defaults for others should be ok. Also please use `--logfile=lc0.log` at first to help debug issues.

```
       --auxengine-path=STRING
               Path to auxiliary chess engine.
               [UCI: AuxEnginePath]

       --auxengine-threshold=1..1000000
               The auxiliary engine is called when a node reaches this many visits
               [UCI: AuxEngineThreshold  DEFAULT: 100  MIN: 1  MAX: 1000000]

       --auxengine-depth=1..100
               Depth for the auxiliary engine to search.
               [UCI: AuxEngineDepth  DEFAULT: 20  MIN: 1  MAX: 100]

       --auxengine-boost=0.00..1000.00
               How much to boost Policy, in percentage
               [UCI: AuxEngineBoost  DEFAULT: 50.00  MIN: 0.00  MAX: 1000.00]

       --auxengine-options=STRING
               Semicolon separated list of UCI options for the auxiliary engine
               e.g. 'Hash value 1024;Threads value 4'
               [UCI: AuxEngineOptions]
```