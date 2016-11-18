Welcome to the CountDown wiki!

###### TimeSpan 计算时间差（时间间隔）
命名空间:System 程序集:mscorlib（在 mscorlib.dll 中）
说明： 
DateTime值类型代表了一个从公元0001年1月1日0点0分0秒到公元9999年12月31日23点59分59秒之间的具体日期时刻。因此，你可以用DateTime值类型来描述任何在想象范围之内的时间。TimeSpan值包含了许多属性与方法，用于访问或处理一个TimeSpan值，
其中的五个重载方法之一的结构 TimeSpan( int days, int hours, int minutes, int seconds ) 
下面的列表涵盖了其中的一部分方法及属性解释 
- Add：与另一个TimeSpan值相加。
- Days:返回用天数计算的TimeSpan值。
- Duration:获取TimeSpan的绝对值。 
- Hours:返回用小时计算的TimeSpan值 
- Milliseconds:返回用毫秒计算的TimeSpan值。 
- Minutes:返回用分钟计算的TimeSpan值。 
- Negate:返回当前实例的相反数。 
- Seconds:返回用秒计算的TimeSpan值。 
- Subtract:从中减去另一个TimeSpan值。 
- Ticks:返回TimeSpan值的tick数。 
- TotalDays:返回TimeSpan值表示的天数。 
- TotalHours:返回TimeSpan值表示的小时数。 
- TotalMilliseconds:返回TimeSpan值表示的毫秒数。 
- TotalMinutes:返回TimeSpan值表示的分钟数。
- TotalSeconds:返回TimeSpan值表示的秒数。
###### InvokeRepeating 重复调用
function InvokeRepeating (methodName : string, time : float, repeatRate : float) : void 
在time秒调用methodName方法；简单说，根据时间调用指定方法名的方法
从第一次调用开始,每隔repeatRate时间调用一次.

```
// 2秒后开始
// 每0.3秒发射一颗炮弹
using UnityEngine;
using System.Collections;
public class example : MonoBehaviour {
	public Rigidbody projectile;
	void LaunchProjectile() {
		Rigidbody instance = Instantiate(projectile);
		instance.velocity = Random.insideUnitSphere * 5;
	}
	public void Awake() {
		InvokeRepeating("LaunchProjectile", 2, 0.3F);
	}
}
```
###### CancelInvoke 取消调用