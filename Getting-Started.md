There are multiple ways how to use the tuio-as3 library. This article will explain the "easiest" one that will get you results pretty quickly and from which you can continue to explore the library's features.

The simplest way to get a project going is to use the TuioManager. 
The TuioManager will dispatch TuioTouchEvents onto objects on the stage which you can handle like normal MouseEvents.

At first we need to create a TuioClient like this:


```as3
var tc:TuioClient = new TuioClient(new UDPConnector("127.0.0.1", 3333));
```

The ```TuioClient``` is the base class that receives the data from your tracker and converts it into Objects which the ```TuioManager``` will use to do his thing.
In order to receive tuio data the ```TuioClient``` needs a connector. Here I used the ```UDPConnector``` but there are two additional ones included in the library (```TCPConnector``` &amp; ```LCConnector```) and you can even write your own connectors. For more information on the connectors you can read the connectors article.

After we have the ```TuioClient``` up and running we can initialize the ```TuioManager```. 
The ```TuioManager``` is a singleton class so we won't create an instance via ```new TuioManager(...);``` but will use the ```init(...)``` function like this:

```as3
var tm:TuioManager = TuioManager.init(stage);
tc.addListener(tm);
```

Note that since v0.8 of the library you have to explicitly add the ```TuioManager``` to the ```TuioClient``` as listener.

Now ```TuioTouchEvents``` should be dispatched on your stage.
Here's a little snippet of code for testing touches on a rectangle.

```as3
tc.addListener(TuioDebug.init(stage)); //a little help to display touches

//draw a simple rectangle to the stage
var myRectangle:MovieClip = new MovieClip();
myRectangle.graphics.beginFill(0x6633cc);
myRectangle.graphics.drawRect(0, 0, 200, 200);

//add the event listener to the rectangle
myRectangle.addEventListener(TuioTouchEvent.TOUCH_DOWN, function(e:TuioTouchEvent):void {
   trace("touchdown! " + e.tuioContainer.sessionID);
});

//add the rectangle to the stage
stage.addChild(myRectangle);
```

In the first line of the snippet I used the ```TuioDebug``` class to display the touches directly on stage without any additional scripting needed. You can find more information on the ```TuioDebug``` features in the article on debugging.

And that's it! Congratulations you have just created your first tuio-as3 lib based multitouch application.