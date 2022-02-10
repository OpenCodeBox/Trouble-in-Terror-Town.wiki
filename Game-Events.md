## General use case

Game Events in TTTSC are used to move data between objects and minimalize spaghetti code, Game Events can also be used by modders to create hooks for certain interactions.

&nbsp;
&nbsp;
&nbsp;
## Usage

### Adding a Game Event Manager (GEM)

&nbsp;

Add a Game Event Manager (GEM) to a game object in your scene.

(Add Component > Game Event Manager)

![GameEventManager](https://i.imgur.com/vZh0F75.png)

---

### Setting Up a Game Event Manager (GEM)

&nbsp;

1. Create an event by pressing the **+** (plus) button.

![PlusButton](https://i.imgur.com/zbaqvZc.png)

&nbsp;

&nbsp;

2. Give your event a name, this name will be later used to find this event in the event list.

![](https://i.imgur.com/f0itZdR.png)

---

### Making a script react to Game Event Sender (GES)

&nbsp;

To make a script react to messages sent from GES you need to have a public void, this void will be triggered each time an event gets triggered.

```csharp
public void VoidWaitingForTestEvent()
{

}
```

&nbsp;

&nbsp;

If you wish to also send data to that void then you need to add a GameEventDataSet parameter.

```csharp
public void VoidWaitingForTestEvent(GameEventDataSet dataSet)
{

}
```

---

### Sending Data and invoking functions

&nbsp;

GEM is using unity's event system so, to invoke a function or send some data you need to add it as a reference to Game Event Sender (GES).

&nbsp;

1. press the + (plus) button to create an event.

![plusButton2](https://i.imgur.com/eDFszdr.png)

&nbsp;

&nbsp;

2. Add a script that you want to invoke and send data when the event gets triggered out.

![GESDragToObject](https://i.imgur.com/86kAnif.png)

&nbsp;

&nbsp;

3. Put a GameObject with your script assigned to it and chose the function that you want to invoke and send data to.

![assignObjectAndSelectFunction](https://i.imgur.com/Dctw3d7.png)

&nbsp;

&nbsp;

4. (optional)
   
   If you only wanna invoke that function then you are ready to go, but if you wish to send data to it too then you need to assign a Game Event Data Set (GEDS) to it.

![showSelectedFunction](https://i.imgur.com/DmmPbMU.png)

---

#### Creating a Game Event Data Sets (GEDS)

&nbsp;

GEDS is a ScriptableObject and it can be created by right-clicking in the project's file explorer and selecting Create > OpenCodeBox > Game Events > Game Event Data Set.

&nbsp;

---

#### Setting Up a Game Event Data Sets (GEDS)

&nbsp;

1. Create a value using the + (plus) button
   
   ![AddAValue](https://i.imgur.com/iIOTAFa.png)

2. Give your value a name
   
   ![GiveItAname](https://i.imgur.com/xIDflkG.png)

3. Select the value type
   
   ![SetType](https://i.imgur.com/Lfu70sb.png)

4. finally set the value to whatever you wish
   
   ![SetValue](https://i.imgur.com/psIfCvI.png)

(you can add as many values as you wish)

![AddAsMuch](https://i.imgur.com/Bc4mddT.png)

---

### Using data from a Game Event Data Set (GEDS)

&nbsp;

To use the data stored in the GEDS you need to loop through the list of events and find one that you are looking for and then we can read all the data in that data set.

&nbsp;

Example:

```csharp
public void VoidWaitingForTestEvent(GameEventDataSet dataSet)
{
    for (int data = 0; data < dataSet.gameEventData.Count; data++)
    {
        var currentData = dataSet.gameEventData[data];
        switch (currentData.valueName)
        {
            case "MapName":
                Debug.Log("Playing on " + currentData.returnString);
                break;
            case "Gamemode":
                Debug.Log("In " + currentData.returnString + " gamemode");
                break;
        }
    }
}
```

Result:

![Result](https://i.imgur.com/JyaqTUZ.png)

&nbsp;

from here you can pretty much do whatever you want.
