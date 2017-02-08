　以下のような構成に変えていく。${system_tool_dir}も対話的に取り入れる。


```
${system_tool_dir} -+- alert    -+- product -+- bin
                    |            |           |
                    |            |           +- conf
                    |            |
                    |            +- product -+- bin
                    |                        |
                    |                        +- conf
                    +- monitor  -+- product -+- bin
                    |            |           |
                    |            |           +- conf
                    |            |
                    |            +- product -+- bin
                    |                        |
                    |                        +- conf
                    |
                    +- routine  -+- product -+- bin
                    |            |           |
                    |            |           +- conf
                    |            |
                    |            +- product -+- bin
                    |                        |
                    |                        +- conf
                    |
                    +- common   -+- conf+- product -+- bin
                    |            |           |
                    |            |           +- conf
                    |            |
                    |            +- product -+- bin
                    |                        |
                    |                        +- conf
                    |
                    +- log      -+- product -+- bin
                                 |           |
                                 |           +- conf
                                 |
                                 +- product -+- bin
                                             |
                                             +- conf



```
