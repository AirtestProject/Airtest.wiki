# 安卓多点触控

利用airtest封装的android motionevent，你可以自己实现一些复杂的多点触控操作

Using android motionevent api provided by airtest, you can make more complicated simulated input, like multi-touch 

```
multitouch_event = [
    DownEvent((100, 100), 0),
    DownEvent((200, 200), 1),
    SleepEvent(1),
    UpEvent(0), UpEvent(1)]

dev.minitouch.perform(multitouch_event)
```
上面是多点触控的例子。非常简单，对吧？更多例子可以参考[playground/android_motionevents.py](https://github.com/AirtestProject/Airtest/blob/master/playground/android_motionevents.py)

Above is an example for multi-touch. It's straight forward, right? More examples is here [playground/android_motionevents.py](https://github.com/AirtestProject/Airtest/blob/master/playground/android_motionevents.py)

# Debug tips
你可以打开手机``设置-开发者选项-显示触摸位置``来调试模拟输入的操作

You can switch on ``settings-developer options-show input position`` on your phone to debug simulated inputs

