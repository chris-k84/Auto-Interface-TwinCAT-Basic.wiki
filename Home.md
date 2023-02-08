# Welcome to the Auto-Interface-TwinCAT-Basic wiki!

## Automation Interface

The Automation Interface is a tool provided by Beckhoff Automation to allow users to automate the process of creating, editting, deploying TwinCAT projects. It also forms the basis bringing TwinCAT into DevOps workflows, allowing the automation of unit testing, build pipelines and deployment tools.

The API is document here: [Automation Interface](https://infosys.beckhoff.com/content/1033/tc3_automationinterface/index.html?id=3954232867334285510).

The API breaks the TwinCAT project elements down into what it calls Tree Items, each element of a project is a Tree Item, whether this is the RealTime or Task nodes or POUs inside PLC projects or EtherCAT terminals on a network.

Each Tree Item has information on itself, its configurations and operations as well as any Parent and Child Tree Items.

The operation of the tool is simple, you essentially treat a project as a set of trees, you start at a trunk, move to a branch, then a branch from that and so on. When you get to your node you perform an operation. For example:

1) Navigate to TwinCAT I/O and create a new EtherCAT Master
2) Navigate to TwinCAT RealTime and create a Task
3) Navigate to TwinCAT SYSTEM -> Tasks -> PlcTask and set cycle time to 10ms

In code that would look like this:

```js
ITcSmTreeItem tasks = _sysMan.LookupTreeItem("TIRT");
ITcSmTreeItem tTask = tasks.CreateChild(taskName, 0, null, null);
```

So you can see the first operation, LookupTreeItem allows you to move around the project the path can be more complex than "TIRT", "for example "TIIC^EtherCATMaster^EK1100" you can find a list of the head pathways [here](https://infosys.beckhoff.com/content/1033/tc3_automationinterface/242772107.html?id=6510770006541543868).

While the second CreateChild, adds a Tree Item to the Tree Item on which its called, so in this case we navigate to the Task Tree Item and create a child, which adds a task to the project.

Behind each Tree ITem is a XML config file, all data on the Tree ITem is stored there. Each Tree Item allows you to Consume (overwrite) the XML with new data and Produce (return current) XML for manipulation. 

A sample of the XML for a Task is given here:

```js
ITcSmTreeItem myTask = TcHandler.LookUpNode("TIRT^NewTask");
XmlDocument xdoc = new XmlDocument();
xdoc.LoadXml(myTask.ProduceXml());
```

This Produces the following:
```xml
<?xml version="1.0"?>

-<TreeItem>
    <ItemName>NewTask</ItemName>
    <PathName>TIRT^NewTask</PathName>
    <ItemType>1</ItemType>
    <ItemId>2</ItemId>
    <ObjectId>#x02010020</ObjectId>
    <ChildCount>0</ChildCount>
    <Disabled>false</Disabled>
    <TreeImageId>4</TreeImageId>
    -<TaskDef>
        <Priority>12</Priority>
        <AmsPort>301</AmsPort>
        <CycleTime>10000</CycleTime>
        <AutoStart>true</AutoStart>
        <IoAtBegin>false</IoAtBegin>
        <ExceedWarning>0</ExceedWarning>
        <CreateSymbols>false</CreateSymbols>
        <ExtSync>false</ExtSync>
        <TickModulo>0</TickModulo>
        <InputUpdatePreTicks>0</InputUpdatePreTicks>
        <DisableFpExceptions>false</DisableFpExceptions>
        <WatchdogStackCapacity>0</WatchdogStackCapacity>
        <CpuAffinity>#x0</CpuAffinity>
    </TaskDef>
    -<TcModuleInstance>
        <DataTypes/>
        -<Module>
            <Name>ADT</Name>
            <CLSID ClassFactory="TcRtsObjects">{01020001-0000-0000-F000-000000000064}</CLSID>
            <InitSequence>PO</InitSequence>
            -<Contexts>
                -<Context>
                    <Id>1</Id>
                    <Name>NewTask</Name>
                    <Priority>12</Priority>
                    <CycleTime>1000000</CycleTime>
                    </Context>
            </Contexts>
            -<Interfaces>
                -<Interface>
                    <IID>{02000002-0000-0000-E000-000000000064}</IID>
                    <Type>ITcTask</Type>
                </Interface>
                -<Interface>
                    <IID>{02000003-0000-0000-E000-000000000064}</IID>
                    <Type>ITcRTimeTask</Type>
                </Interface>
                -<Interface>
                    <IID>{0300001E-0000-0000-E000-000000000064}</IID>
                    <Type>ITcCyclicCaller</Type>
                </Interface>
                -<Interface>
                    <IID>{0300001F-0000-0000-E000-000000000064}</IID>
                    <Type>ITcIoCyclicCaller</Type>
                </Interface>
            </Interfaces>
            -<Parameters>
                -<Parameter>
                    <Name>CycleTime</Name>
                    <BitSize>32</BitSize>
                    <BaseType>UDINT</BaseType>
                    <PTCID>#x02001001</PTCID>
                </Parameter>
                -<Parameter>
                    <Name>Priority</Name>
                    <BitSize>32</BitSize>
                    <BaseType>UDINT</BaseType>
                    <PTCID>#x02001002</PTCID>
                    <PTCID>#x01020001</PTCID>
                </Parameter>
            </Parameters>
            <InstanceName>NewTask</InstanceName>
            <OTCID>#x02010020</OTCID>
            -<ParameterValues>
                -<Value>
                    <Name>CycleTime</Name>
                    <Value>#xf4240</Value>
                </Value>
                -<Value>
                    <Name>Priority</Name>
                    <Value>#xc</Value>
                </Value>
            </ParameterValues>
        </Module>
    </TcModuleInstance>
</TreeItem>
``` 

As you can see there is a large amount of information just on a Task Tree Item.


