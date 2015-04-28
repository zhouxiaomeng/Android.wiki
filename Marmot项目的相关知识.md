volley() 需要两个数据： 请求成功了怎么办，请求失败了怎么办，
失败：统一在Event中做了处理
成功：有两种处理，根据请求的数据进行分的：OnListLoadFinished(),OnObjectLoadFinished();
前者返回的是List列表（列表中数据显示为：
success

{
    "status": 0, 
    "message": null, 
    "data": [
        {
            "stat_date": "2015-04-23", 
            "min_vid": "60001016", 
            "max_vid": "60001079", 
            "upgraded_count": 1
        }
    ]
}

后者返回List{但是里面是 Object 类型，List列表的累加}
"status": 0, 
    "message": null, 
    "data": {
        "pageSize": 20, 
        "pageNumber": 1, 
        "totalPage": 3, 
        "totalRow": 45, 
        "list": [
            {
                "Id": 37231, 
                "date": 1429808769000, 
                "customerid": 3, 
                "sitename": "G-国航", 
                "domain": "www.airchina.com.cn", 
                "companyname": "中国国际航空股份有限公司", 
                "type": "", 
                "name": "国内机票单程Web搜索-中国国际航空", 
                "wrapperid": "10fd34947fz", 
                "kind": "0", 
                "godate": "", 
                "cstimes": "[{\"beginTime\":\"00:00\",\"endTime\":\"23:59\",\"weeks\":\"1 2 3 4 5 6 7\"}]", 
                "isonline": "true", 
                "isupdate": "true", 
                "mark": "", 
                "sort": 1000
            }
        ]
    }



）