# User Guide

The wiki section of this repository provides details of the classes that are available library. Complete Javadoc can also be found [here](https://buabook.github.io/javadoc/java-kdb-communication/).

The list below gives the packages provided by this library along with the functionality:

* `com.buabook.kdb.connection`:
    * [KdbProcess](https://github.com/BuaBook/java-kdb-communication/wiki/KdbProcess): Connection definition (with username and password support)
    * [KdbConnection](https://github.com/BuaBook/java-kdb-communication/wiki/KdbConnection): A kdb connection with reconnect support
* `com.buabook.kdb.consumer`:
    * [KdbConsumer / KdbConsumerThread](https://github.com/BuaBook/java-kdb-communication/wiki/KdbConsumer): Real-time streaming data consumer (generally from tickerplant)
* `com.buabook.kdb.data`:
    * [KdbDict](https://github.com/BuaBook/java-kdb-communication/wiki/KdbDict): Java friendly `Dict`
    * [PrintableDict](https://github.com/BuaBook/java-kdb-communication/wiki/PrintableDict): Replacement for `Dict` with `toString` and `getSize` support
    * [KdbTable](https://github.com/BuaBook/java-kdb-communication/wiki/KdbTable): Java friendly `Flip`
* `com.buabook.kdb.exceptions`: Custom exceptions thrown from other classes within this library
* `com.buabook.kdb.interfaces`: Interfaces that are used to integrate with other classes within this library
* `com.buabook.kdb.publisher`:
    * [KdbPublisher / KdbPublisherThread](https://github.com/BuaBook/java-kdb-communication/wiki/KdbPublisher): Data publisher (generally to TickerPlant)
    * [KdbPublisherManager](https://github.com/BuaBook/java-kdb-communication/wiki/KdbPublisherManager): Multiple publisher manager
* `com.buabook.kdb.query`:
    * [KdbSyncQuery / KdbAsyncQuery](https://github.com/BuaBook/java-kdb-communication/wiki/KdbQuery): Synchronous and asynchronous querying
* `com.buabook.kdb`:
    * [Converters](https://buabook.github.io/javadoc/java-kdb-communication/com/buabook/kdb/Converters.html): Java to kdb object converters
    * [Dicts](https://buabook.github.io/javadoc/java-kdb-communication/com/buabook/kdb/Dicts.html): `Dict` helpers
    * [Flips](https://buabook.github.io/javadoc/java-kdb-communication/com/buabook/kdb/Flips.html): `Flip` helpers
    * [Types](https://buabook.github.io/javadoc/java-kdb-communication/com/buabook/kdb/Types.html): Java to kdb type mappings