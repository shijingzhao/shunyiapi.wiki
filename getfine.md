## 获取推荐榜

### method
- GET

### url
- ticket/getfine?tId=1&page=1

### 参数

|参数名|必选|类型|说明  |
|:----|:----|:----- |-----|
|page |Y    |string |页码  |

```
{
    "code": 0,
    "msg": "ok",
    "result": [
        {
            "tId": 1,
            "title": "开心麻花五星贺岁大戏《瞎画艺术家》",
            "cover": "https://pimg.dmcdn.cn/perform/project/1797/179734_n.jpg?_t=1571882359361&x-oss-process=image/quality,q_60/format,webp",
            "isFine": 1
        },
        {
            "tId": 14,
            "title": "国家大剧院制作莎士比亚话剧《仲夏夜之梦》",
            "cover": "https://pimg.dmcdn.cn/perform/project/1799/179953_n.jpg?_t=1572339496799",
            "isFine": 1
        },
        {
            "tId": 3,
            "title": " 徐帆、濮存晰、郭达等领衔主演-国家大剧院与广州话剧艺术中心",
            "cover": "https://img.alicdn.com/bao/uploaded/i1/2251059038/O1CN01gcX37H2GdSD80hWxK_!!0-item_pic.jpg_q60.jpg_.webp",
            "isFine": 2
        },
        {
            "tId": 5,
            "title": "百老汇摇滚音乐剧《吉屋出租RENT》中文版-北京站",
            "cover": "https://img.alicdn.com/bao/uploaded/i3/2251059038/O1CN01b5Qx9N2GdSCgOLZJj_!!0-item_pic.jpg",
            "isFine": 3
        },
        {
            "tId": 9,
            "title": "首都剧场-人艺实验剧场",
            "cover": "https://pimg.dmcdn.cn/perform/project/1798/179826_n.jpg?_t=1571641709531",
            "isFine": 4
        },
        {
            "tId": 7,
            "title": "开心麻花贺岁双戏9折优惠套餐一：《贼想得到你》+《瞎画艺术家》",
            "cover": "https://img.alicdn.com/bao/uploaded/i2/2251059038/O1CN01uSo4hM2GdSD5ys50k_!!0-item_pic.jpg",
            "isFine": 5
        },
        {
            "tId": 8,
            "title": "听见美·濮哥读美文朗诵会",
            "cover": "https://img.alicdn.com/bao/uploaded/i3/2251059038/O1CN01NO52r12GdSD3ORUXi_!!0-item_pic.jpg",
            "isFine": 6
        },
        {
            "tId": 10,
            "title": "央华戏剧 · 世界经典大型舞台剧《犹太城》",
            "cover": "https://pimg.dmcdn.cn/perform/project/1795/179578_n.jpg?_t=1571446952624",
            "isFine": 7
        },
        {
            "tId": 11,
            "title": "话剧：《天边外》",
            "cover": "https://pimg.dmcdn.cn/perform/project/1798/179826_n.jpg?_t=1571641709531",
            "isFine": 8
        },
        {
            "tId": 12,
            "title": "悬疑惊悚喜剧《醉后赢家》",
            "cover": "https://pimg.dmcdn.cn/perform/project/1795/179578_n.jpg?_t=1571446952624",
            "isFine": 9
        }
    ]
}
```