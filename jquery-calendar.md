# 基于jQuery的日期选择插件

![日期插件演示](http://7te96d.com1.z0.glb.clouddn.com/calendar.gif)

> 长期从事企业内部系统（ITSS、OA）开发的场务，经历四五次的修改，一次次整理思路，现在总算有了一个样子。

> 开发中很多BUG的发现要多亏项目应用中团队成员测试和需求的多变，现在的日期不敢保证没有任何问题，但是会一直维护下去！

### 插件依赖和兼容

* jQuery@1.8.3

本插件依赖1.8.3版本的jQuery进行的开发，但是使用的都是jQuery基本功能，预计其他1.x（支持`on/off`方法）版本的jQuery应该都能兼容。使用者可以自己测试。

* 已在chrome，firefox，ie8+上测试正常使用

### 功能

* 文本框选择日期，年[月[日[时[分[秒]]]]]的格式
* 四种视图切换，月视图、年视图、十年视图、世纪视图的同级切换，父子级切换
* 直接展示的日期界面，一般用于展示类似签到、计划日历等
* 日期点击、悬浮事件的自定义配置接口
* 区间日期（开始日期-结束日期）的关联选择
* 设置有效可选择日期 
* 日期格式自定义
* 日期初始界面自定义
* 月份、星期、按钮文本的国际化、星期的起始编号（周日为0）

### 调用方法

> 调用前请确认引入`jquery.js` `jquery.calendar.js` `jquery.calendar.css`，支持AMD模块化调用

* 直接展示型日历插件，假设包裹插件界面的用户标签为`div#cal`

```javascript
$('#cal').calendar({
  active: true,
  closable: false
});
```

* 文本框点击触发日期插件，假设文本框为`input:text#selCal`

```javascript
$('#selCal').calendar();
```

* 区间日期（开始-结束）选择插件，假设起始日期为`input:text#startDate`，结束日期为`input:text#endDate`，起始结束日期不能为同一天

```javascript
$.calendarPair({
  start: $('#startDate'),
  end: $('#endDate'),
  touchable: false
});
```

### 参数说明

> 以下参数均表示`obj.calendar(options)`调用时`options`对象中参数

| 参数Key | 参数Value类型 | 参数Value默认值 | 说明  |
| -------- |:--------:|:--------:| ----- |
| style    | String | null | 自定义日期主题类型样式，可以通过编写自定义CSS文件覆盖以渲染成自己想要的日期样式 |
| size | Number | 0 | 可以设置为1-6中任意数字，确认赋值取「年月日时分秒」中的前几位，为0时取前6位 |
| active | Boolean | false | 是否自动打开显示 |
| closable | Boolean | true | 日期界面是否可以被关闭 |
| enable | Array(2) | new Array(2) | 可点击选择的日期范围，数组长度为2，元素为`undefined`时表示没有限制，例如设置只能选今天之前的日期可以设置为`enable: [undefined, new Date]` |
| zIndex | Number | 798 | 赋值型日期插件弹出时的`z-index`值 |
| format | String | 'yyyy-MM-dd hh:mm:ss' | 日期显示格式化，配合size属性，取交集决定最终赋值日期的格式和长度，自定义格式请保证和默认值匹配的大小写、顺序和字母长度，如`yyyy/MM/dd hh:mm:ss` |
| date | Date | null | 非赋值型日期默认显示月份界面，默认取当前本地时间 |
| weekStart | Number | 0 | 月视图中星期的起始编号，0表示周日，1-6表示周一到周六 |
| weekText | String | 见源码 | 空格隔开的7个星期显示文本 |
| monthText | String | 见源码 | 空格隔开的12个月份的显示文本 |
| timeText | String | `'时分秒'` | 长度为3的字符串，对应字符分别时分秒的单位 |
| time | Boolean | false | 是否显示时间编辑视窗 |
| timeTip | Array(2) | 见源码 | 时间编辑时提示操作文字 |
| todayBtn | Boolean | false | 是否显示`今天`按钮 |
| todayText | String | `'今天'` | 按钮文本 |
| clearBtn | Boolean | false | 是否显示`清除`按钮 |
| clearText | String | `'清除'` | 按钮文本 |
| clear | Function | null | 清除文本值后回调 |
| change | Function | null | 文本值重新被赋值后回调方法，具体介绍见下文 |
| after | Function | null | 生成月视图之后，对每日做特殊处理，具体介绍见下文 |
| dateClick | Function | null | 日期点击事件，具体介绍见下文 |
| dateMouseover | Function | null | 日期鼠标悬停事件 |
| dateMouseleave | Function | null | 日期鼠标离开事件 |

#### 配置参数中几个参数的特别说明

* `format`，请保证年月日时分秒的顺序，如果调整了年月日的顺序，size必须>=3，否则解析日期会错乱
* `timeTip`，时间编辑提示文字，请不要写太长，否则超出换行就丑了
* `change`，clear方法调用不会触发change方法
* `after`，参数说明如下

| 传参 | 说明 |
| -------- | ----- |
| year | 所在年 |
| month | 所在月 |
| dateList | 生成并显示的月份中所有日期列表数组，格式为`[{date: Date, target: $dom}, ...]`，target表示月份中每一天对应html中的`<li>`元素，date表示该元素对应的日期 |

例如给当前的周六周日添加一个新的样式`calendar-weekend`,然后在自己的样式表中渲染这个class

```javascript
after: function (year, month, dateList) {
  $.each(list, function (i, item) {
    var w = item.date.getDay();
    if (w === 0 || w === 6) {
      item.target.addClass('calendar-weekend');
    }
  });
}
```

* `dateClick` `dateMouseover` `dateMouseleave`

| 传参 | 说明 |
| -------- | ----- |
| date | 事件触发日期 |
| $ele | 事件触发元素jQuery对象 |

触发事件日期必须在有效日期范围（参数enable）内，否则不会触发事件

### 区间日期（开始-结束）日期参数说明

| 参数Key | 参数Value类型 | 参数Value默认值 | 说明  |
| -------- |:--------:|:--------:| ----- |
| start    | jQuery Dom对象 | null | 起始日期文本框jQuery对象 |
| end | jQuery Dom对象 | null | 结束日期文本框jQuery对象 |
| touchable | Boolean | undefined | 开始结束日期是否可以为同一天，不设置则为true |
| scope | Function | null | 特殊定义方法，介绍见下文 |

* 以上四个参数是为区间日期的专属参数，其他配置参数均代表日期插件参数，在前面已经做了说明
* 方法`scope`说明

当时做这个方法是因为项目中有一个需求，要求区间必须在同一年，这时enable就不能完全满足要求，它是动态的，方法调用如下

```javascript
scope: function (date) { // date 表示起始或者结束日期被点击后的日期时间对象
  var year = date.getFullYear();
  return [new Date(year, 0, 1), new Date(year, 11, 31)]; // 重新设置enable属性为所选日期所在年
}
```