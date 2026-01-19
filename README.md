# Title

Documentation repo for converters.

# Getting Started

This is a simple tutorial for design and Simulation of boost converter.

 - Install **PLECS STANDALONE** in the system  and open it. 
 - Create a new model _BoostConverter_:Click `Create->new model` OR (`Ctrl+n`).
 - Open the library browser: `SchematicPage->Window->Library Browser`or (`Ctrl+l`).
 - **Select Library Elements** :
   - Select DC voltage source (`Library Browser->Electrical->Sources->Voltage Source DC`): Drag and Drop it in the schematic page
   - Inductor/Resistor/Capacitor (`LibraryBrowser-> Electrical-> Passive Components-> Inductor/Resistor/Capacitor`)
   - MOSFET/Diode (`LibraryBrowser->Electrical->Power Semiconductors-> MOSFET/Diode`)
   - Ammeter/Voltmeter (`LibraryBrowser->Electrical->Meters->Ammeter/Voltmeter`)
   - Scope/Display(`Library->System-> Scope/Display`)
   - Pulse Generator ( `Library->Control->Sources-> Pulse Generator`)
   - **SAVE**: `File->SavAs`

- **Draw Schematic**
![Boost Converter Schematic](images/plecs-schematic-buck.jpeg)

We are going to wire the above schemtic.
- **Basic Schematic Commands**:
  - To fit whole schematic in the screen: `View -> Normal(100%)` (`Ctl+*`)
  - Drag elements: `Left-click->Drag`
    - **NOTE** For connected device, `MiddleClick -> Drag` to move without draging the wires.
  - Rotate/Flip: `Select Element -> Ctrl+R/F`
  - Copy/Paste: `Ctrl+C/V`
  - Connecting Wires: `SelectNode` (Plus sign appears) `-> LeftClick -> Drag` to connecting node.
  - Changing Parameters for eg. Scope: `DoubleClick` on elemet, `File-> ScopeParameters -> no Of Plots` 
  - **NOTE** Keep saving
  - Changing _Instance Name_ : `DoubleClick` on the name of the instance (eg. `V_dc`) and change the name.
- **Update schematic Parameters**:
  - `V_dc`: 24 V
  - Diode : $V_f = 0.8V$ , $R_{ON} = 0.8 \Omega$
  - MOSFET: $R_{ON}=0.1 \Omega$  
  - Inductor: $L = 1m H$
  - Capacitor: $C = 100 \mu F$
  - Resistors: $R1 = 10 \Omega$
  - Pulse Source: $Freq = 50e3 Hz$
- **Simulation**
   - To start the simulation (`Simulation->Start`) OR (`Ctrl+t`).
   - To set the time span of simulation:`Simulation->Simulation parameters->Time span` OR (`Ctrl+l`)
   - Observe the Output volatage on the display block.
   - The output voltage should be higher than the input voltage,here it should be `V_m1`: 52.6006 V.
