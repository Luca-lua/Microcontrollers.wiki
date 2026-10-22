# Base Setup
#### This Article includes:
1. [Project requirements](#1-Project-requirements)
2. [Adding libraries](#2-Adding-libraries)
3. [Configure project xml](#3-Configure-project-xml)
4. [Program.cs setup](#4-Programcs-setup)
5. [Creating a microcontroller](#5-Creating-a-microcontroller)
6. [Adding elements to the simulation](#6-Adding-elements-to-the-simulation)
7. Logic wiring

## 1. Project requirements
> In this example i recommend using **Visual Studio**.

- Create a C# Console Application using **.NET 10.0 (LTS)**.
- Go to the [latest release](https://github.com/Luca-lua/Microcontrollers/releases/latest) and download all required libraries. For this setup guide those are Microcontrollers.zip and ScematicEditor.zip.
- Unzip these files and put them in a place where you will find them in the future.

## 2. Adding libraries
- Download the [Skiasharp](https://www.nuget.org/packages/SkiaSharp/) library with Nuget.
- Add the downloaded libraries to your Project.

## 3. Configure project xml
- Do the following in the project xml:
```XML
<PropertyGroup>
  <OutputType>Exe</OutputType>
REPLACE THIS
  <TargetFramework>net10.0</TargetFramework>

WITH 
  <TargetFramework>net10.0-windows</TargetFramework>
  <UseWindowsForms>true</UseWindowsForms>

  <ImplicitUsings>enable</ImplicitUsings>
  <Nullable>enable</Nullable>
</PropertyGroup>
```

## 4. Program.cs setup
### Initialize the Simulation

> **Main** inside **Program.cs**
```csharp
// Creates new Simulation-window with size 500x500px
SimulationSpace simulation = new SimulationSpace(500, 500);

// Code here

await simulation.RunControllers(new CancellationToken());
```

### Initialize the Scematiceditor
When running the Microcontrollers a JsonDiagram path is shown in the console.
This path is needed for **ScematicEditor.exe** to run.


On first start of **ScematicEditor.exe** the file **JSONDiagramPath.txt** is generated, 
this file must contain the path to your JsonDiagram file.

## 5. Creating a microcontroller
#### Every Lua block also called **microcontroller** in the library, is a class inheriting from **IMicrocontroller**

```csharp
// basic setup
internal class MyController1 : IMicrocontroller
{
    public async Task Execute(Controller_Input Input, Controller_Output Output, ControllerGraphics Screen)
    {
        // runs every tick 
    }
}
// Code inside of Execute will run every tick.
// Input contains all data beeing funneled into the input composite port.
// Output lets you funnel data out of the Microcontroller.
// Screen is used to write to the screen buffer.
```

## 6. Adding elements to the simulation
```csharp
// Creates new Simulation-window with size 500x500px
SimulationSpace simulation = new SimulationSpace(500, 500);

// Adds Microcontroller to simulationque >> class has to inherit from IMicrocontroller
simulation.AddMicrocontroller("Controller1",new MyController1());

// Adds a MonitorComponent with a resolution of 64x64px with a real pixel size of 250x250px
simulation.addMonitor("MainVideoOut", new Size(64, 64), new Size(250, 250));

// Adds a LogicComponent >> class has to inherit from ILogicGate >> ID has to be unique
simulation.addLogicGate(1, new AndGate());

// Run the simulation >> should be last command in program
await simulation.RunControllers(new CancellationToken());
```

## 7. Logic wiring
#### Logic components can be wired with ScematicEditor.exe
<img width="1223" height="573" alt="image" src="https://github.com/user-attachments/assets/25d4dc8f-95c3-4115-8d03-298ad2d13cde" />
