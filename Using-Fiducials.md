tuio-as3 offers support for interaction with fiducials. There are two approaches in which fiducial interaction can be implemented:

* Callbacks and the TuioManager
* TuioFiducialEvents and the TuioManager

Basically, both approaches support the same functionality. However, they have advantages and disadvantages for certain purposes. The callback mechanism is better suited for global fiducial interaction where you want an application to globally react in a certain way if a fiducial with a certain id is put on the surface. The event approach might do better for local interaction with ```DisplayObject```s on the stage.

For instance, you could have a fiducial stamp with the fiducial id 5 that allows you to add a rectangle to the stage by putting this stamp on the surface. Using a callback for the id 5 would be appropriate to do this. Additionally, you could have a resize fiducial. By putting this fiducial on top of an arbitrary rectangle on the surface and rotating it, the rectangle is resized. For this purpose, you can register fiducial event listeners on the rectangles.

The following explains the callback mechanism and the event approach.

# Fiducial Interaction with Callbacks and the TuioManager
The ```TuioManager``` provides a callback mechanism for fiducial interaction, where you globally register a callback class for a certain fiducial id. As soon as you put a fiducial with the registered id on the surface, move it, rotate it or remove it, the callback methods of the callback class will be automatically called. This code registers, for instance, the fiducial id 1 with the ```TuioManager```:

```as3
public class FiducialCallbackTest extends Sprite implements ITuioFiducialReceiver{
   public function FiducialCallbackTest(){
      if(stage){
         TuioManager.getInstance().
         registerFiducialReceiver(this,1);
      }
   }
   //…
}
```
Note that ```FiducialCallbackTest``` implements the ```ITuioFiducialReceiver``` callback interface.

As soon as a fiducial with the id 1 is put on the surface, the ```onAdd``` method of ```FiducialCallbackTest``` will be automatically called:

```as3
public function onAdd(evt:TuioFiducialEvent):void{
   this.x = evt.x;
   this.y = evt.y;
}
```
In this example the graphical representation of ```FiducialCallbackTest``` will be moved to the position where the fiducial has been put.

Similar to the ```onAdd``` method, the ```onMove``` method updates the position of the graphical representation of ```FiducialCallbackTest```:

```as3
public function onMove(evt:TuioFiducialEvent):void{
   this.x = evt.x;
   this.y = evt.y;
}
```

If the fiducial is rotated on the surface, the onRotate method will be called and rotates the graphical representation:

```as3
public function onRotate(evt:TuioFiducialEvent):void{
   this.rotation = evt.rotation;
}
```

Eventually, when the fiducial is removed from the surface, the ```onRemove``` method will be called:

```as3
public function onRemove(evt:TuioFiducialEvent):void{
   this.x = -200;
   this.y = -200;
}
```
In this example, the graphical representation is moved to a place where it is invisible to a user.

Additional to this basic functionality, the callback mechanism offers a workaround for an erroneous behavior of some fiducial trackers: Although a fiducial might lay on the surface, a tracker sometimes cannot track this fiducial in a few subsequent frames and thus tells applications via TUIO that the fiducial has been removed. Actually, this would cause the application to call the ```onRemove``` callback method for this fiducial. However, in one of the next frames, the tracker might re-track the fiducial on the surface and tell the application that this fiducial has been added to the surface, causing the application to (actually) call the ```onAdd``` method. This can lead to an odd behavior, where the graphical representation for the fiducial starts to flicker. Although this is an erroneous behavior of the tracker or the setup of the interactive surface, tuio-as3 provides means to prevent the graphical representation from flickering. Therefore, the ```TuioManager``` has a property called ```timeoutTime``` that tells the ```TuioManager``` to wait for ```timeoutTime``` before ```onRemove``` is called. By default this value is set to 1000 ms. You can set ```timeoutTime``` to any value you like. If you do not like this behavior, you can set it to 0:

```as3
TuioManager.getInstance().timeoutTime = 0;
```

As an immediate alternative to ```onRemove```, ```TuioManager```’s callback method ```onNotifyRemoved``` informs you directly when the tracker tells that a fiducial has been removed:

```as3
public function onNotifyRemoved(evt:TuioFiducialEvent, timeout:Number):void{
   this.fiducialClock = new FiducialClock(timeout, stage.frameRate, 30);
   this.addChild(this.fiducialClock);
   this.fiducialClock.start();
}
```
The parameter ```timeout``` of ```onNotifyRemoved``` contains the time when ```onRemove``` will be called. You can use this time to somehow animate the background of the graphical representation in order to visualize the user that the graphical representation will be removed soon. In this example, ```fiducialClock``` is a ring that is animated to disappear throughout the timeout. If the tracker accidently tells the application that a certain fiducial has been removed although it has not been physically removed, the ring will start to disappear and the user will not see it because the fiducial covers the ring (which is nice because the user should not see any changes). If the fiducial has been physically removed, the user will see the ring and gets a feedback after the fiducial’s removal and thus does not get the impression that the application is buggy because it takes ‘so long’ until the grahics disappear.

Complementary to ```onNotifyRemoved```, the callback method ```onNotifyReturned``` is called when a certain fiducial has been tracked again before ```timeoutTime``` has expired. Example:

```as3
public function onNotifyReturned(evt:TuioFiducialEvent):void{
   this.removeChild(this.fiducialClock);
}
```
You can <a href="http://code.google.com/p/tuio-as3/downloads/detail?name=TUIO_AS3_Fiducial_Examples.zip">download the example code (Flash Builder 4 project included)</a> and find a callback example in the class ```FiducialCallbackTest```.

# Fiducial Interaction with Events and the TuioManager
Alternatively to the callback mechanism, tuio-as3 offers an event driven fiducial interaction approach. You can add ```TuioFiducialEvent``` listeners to ```DisplayObject```s on the stage. There are similar types of ```TuioFiducialEvent```s to callback methods: ```ADD```, ```REMOVE```, ```MOVE```, ```ROTATE```, ```NOTIFY_REMOVED``` and ```NOTIFY_RETURNED``` (for an explanation of the last two events see in the callback section). Additionally, there are the events ```OVER``` and ```OUT``` (similar to ```MOUSE_OVER``` and ```MOUSE_OUT``` when interacting with a mouse). The main difference of the event approach as compared to the callback mechanism is that the events are triggered regardless to the id of the fiducial. Hence, you always have to check in your event listener methods which type of fiducial triggered the event.

I will not go into further detail of the event approach here, as event listeners are quite common for Actionscript and thus self-explanatory. You can <a href="http://code.google.com/p/tuio-as3/downloads/detail?name=TUIO_AS3_Fiducial_Examples.zip">download the example code (Flash Builder 4 project included)</a> and find a fiducial event listener example in the class ```FiducialEventListenerTest```.

Again: <a href="http://code.google.com/p/tuio-as3/downloads/detail?name=TUIO_AS3_Fiducial_Examples.zip">Download the example code (Flash Builder 4 project included)</a>.