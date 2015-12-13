Sometimes you might want to convert the native `TouchEvent`s into `TuioTouchEvent`s because there may be no tuio driver or tuiobridge for your touchscreen. This can be done with the `NativeTuioAdapter` which you simply have to use like the `TuioClient` and will convert Flash's native `TouchEvent`s into `TuioTouchEvent`s.

```as3
import org.tuio.adapters.*;
//...
var nta:NativeTuioAdapter = new NativeTuioAdapter(stage);
var tm:TuioManager = TuioManager.init(stage);
nta.addListener(tm)
```

The `NativeTuioAdapter` can also be used with `TuioDebug`.

```as3
import org.tuio.adapters.*;
//...
var nta:NativeTuioAdapter = new NativeTuioAdapter(stage);
var tm:TuioManager = TuioManager.init(stage);
var tDbg:TuioDebug = TuioDebug.init(stage);

nta.addListener(tm);
nta.addListener(tDbg);
```

# What about the Mouse

Converting `MouseEvent`s into `TuioTouchEvent`s works the same way and also gives you the same possibilities of using the `TuioManager` and the `TuioDebug` or not.

```as3
import org.tuio.adapters.*;
//...
var mta:MouseTuioAdapter = new MouseTuioAdapter(stage);
var tm:TuioManager = TuioManager.init(stage);
var tDbg:TuioDebug = TuioDebug.init(stage);

mta.addListener(tm);
mta.addListener(tDbg);
```