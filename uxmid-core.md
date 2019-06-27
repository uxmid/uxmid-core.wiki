> # uxmid-core

### Index

#### Enumerations

* [BroadcastPriority](enums/broadcastpriority.md)
* [CommandPairState](enums/commandpairstate.md)
* [CommandPathState](enums/commandpathstate.md)
* [LogLevel](enums/loglevel.md)
* [PathAnchor](enums/pathanchor.md)
* [WorkbenchStatus](enums/workbenchstatus.md)
* [WorkerState](enums/workerstate.md)

#### Classes

* [Activator](classes/activator.md)
* [Application](classes/application.md)
* [ApplicationContextBase](classes/applicationcontextbase.md)
* [ApplicationEventArgs](classes/applicationeventargs.md)
* [ArgumentException](classes/argumentexception.md)
* [Broadcast](classes/broadcast.md)
* [BroadcastContext](classes/broadcastcontext.md)
* [BroadcastContract](classes/broadcastcontract.md)
* [BroadcastManager](classes/broadcastmanager.md)
* [BroadcastReceiverEntry](classes/broadcastreceiverentry.md)
* [BroadcastReceiverProvider](classes/broadcastreceiverprovider.md)
* [CancelEventArgs](classes/canceleventargs.md)
* [CharUtils](classes/charutils.md)
* [CommandBase](classes/commandbase.md)
* [CommandCollection](classes/commandcollection.md)
* [CommandContext](classes/commandcontext.md)
* [CommandExecutor](classes/commandexecutor.md)
* [CommandExecutorContext](classes/commandexecutorcontext.md)
* [CommandExpression](classes/commandexpression.md)
* [CommandExpressionParser](classes/commandexpressionparser.md)
* [CommandOptionCollection](classes/commandoptioncollection.md)
* [ConsoleLogHandler](classes/consoleloghandler.md)
* [EnumEntry](classes/enumentry.md)
* [EnumUtils](classes/enumutils.md)
* [Enumerator](classes/enumerator.md)
* [EventArgs](classes/eventargs.md)
* [EventEntry](classes/evententry.md)
* [EventProvider](classes/eventprovider.md)
* [EventProviderFactory](classes/eventproviderfactory.md)
* [Exception](classes/exception.md)
* [InvalidOperationException](classes/invalidoperationexception.md)
* [KeyValuePair](classes/keyvaluepair.md)
* [LocalStorage](classes/localstorage.md)
* [LogEntry](classes/logentry.md)
* [Logger](classes/logger.md)
* [Map](classes/map.md)
* [RegexUtils](classes/regexutils.md)
* [ServiceEntry](classes/serviceentry.md)
* [ServiceProvider](classes/serviceprovider.md)
* [ServiceProviderFactory](classes/serviceproviderfactory.md)
* [ServiceStorage](classes/servicestorage.md)
* [ServiceStorageBase](classes/servicestoragebase.md)
* [Set](classes/set.md)
* [StringReader](classes/stringreader.md)
* [StringUtils](classes/stringutils.md)
* [Type](classes/type.md)
* [WorkbenchBase](classes/workbenchbase.md)
* [WorkerBase](classes/workerbase.md)
* [WorkerStateChangedEventArgs](classes/workerstatechangedeventargs.md)

#### Interfaces

* [IApplicationModule](interfaces/iapplicationmodule.md)
* [IBroadcastReceiver](interfaces/ibroadcastreceiver.md)
* [IBroadcastReceiverProvider](interfaces/ibroadcastreceiverprovider.md)
* [ICommand](interfaces/icommand.md)
* [ICommandExecutor](interfaces/icommandexecutor.md)
* [ICommandExpressionParser](interfaces/icommandexpressionparser.md)
* [ICredential](interfaces/icredential.md)
* [IDisposable](interfaces/idisposable.md)
* [IEnumerable](interfaces/ienumerable.md)
* [IEnumerator](interfaces/ienumerator.md)
* [IEventProvider](interfaces/ieventprovider.md)
* [IEventProviderFactory](interfaces/ieventproviderfactory.md)
* [ILogHandler](interfaces/iloghandler.md)
* [IMap](interfaces/imap.md)
* [IServiceBuilder](interfaces/iservicebuilder.md)
* [IServiceProvider](interfaces/iserviceprovider.md)
* [IServiceProviderFactory](interfaces/iserviceproviderfactory.md)
* [IServiceStorage](interfaces/iservicestorage.md)
* [ISet](interfaces/iset.md)
* [IWorkbench](interfaces/iworkbench.md)
* [IWorker](interfaces/iworker.md)

#### Variables

* [CREDENTIALL_SYMBOL](globals.md#const-credentiall_symbol)
* [chars](globals.md#const-chars)
* [receivers](globals.md#const-receivers)

#### Functions

* [command](globals.md#command)
* [injectable](globals.md#injectable)
* [receivable](globals.md#receivable)

## Variables

### `Const` CREDENTIALL_SYMBOL

● **CREDENTIALL_SYMBOL**: *string* = "__credential__"

*Defined in [application/application-context-base.ts:10](https://github.com/uxmid/uxmid-core/blob/ffdf4ab/src/application/application-context-base.ts#L10)*

___

### `Const` chars

● **chars**: *string[]* =  ["0","1","2","3","4","5","6","7","8","9","A","B","C","D","E","F","G","H","I","J","K","L","M","N","O","P","Q","R","S","T","U","V","W","X","Y","Z"]

*Defined in [common/string-utils.ts:2](https://github.com/uxmid/uxmid-core/blob/ffdf4ab/src/common/string-utils.ts#L2)*

___

### `Const` receivers

● **receivers**: *[Map](classes/map.md)‹*`Function`*, *[IBroadcastReceiver](interfaces/ibroadcastreceiver.md)*›* =  new Map<Function, IBroadcastReceiver>()

*Defined in [broadcast/receivable.ts:8](https://github.com/uxmid/uxmid-core/blob/ffdf4ab/src/broadcast/receivable.ts#L8)*

___

## Functions

###  command

▸ **command**(`path`: string): *`(Anonymous function)`*

*Defined in [commands/command.ts:12](https://github.com/uxmid/uxmid-core/blob/ffdf4ab/src/commands/command.ts#L12)*

标注当前类型是一个可通过命令执行器执行的命令。

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`path` | string |   |

**Returns:** *`(Anonymous function)`*

___

###  injectable

▸ **injectable**(`providerName?`: string): *`(Anonymous function)`*

*Defined in [services/injectable.ts:8](https://github.com/uxmid/uxmid-core/blob/ffdf4ab/src/services/injectable.ts#L8)*

标注当前类型是一个可注入的服务。

**`summary`** 如果未指定 providerName 参数则默认注入至默认服务容器中。

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`providerName?` | string | 服务容器名称。  |

**Returns:** *`(Anonymous function)`*

___

###  receivable

▸ **receivable**(`uri`: string, `priority?`: number): *`(Anonymous function)`*

*Defined in [broadcast/receivable.ts:15](https://github.com/uxmid/uxmid-core/blob/ffdf4ab/src/broadcast/receivable.ts#L15)*

标注当前类型是一个广播接收器。

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`uri` | string | 广播描述符。 |
`priority?` | number | 广播优先级。  |

**Returns:** *`(Anonymous function)`*

___