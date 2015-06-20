
列表页“加载更多”Ajax请求的数据结构：


{


    "result": 1, //1为成功，0为失败

    "errorcode": 0, //0为成功，其他错误码待整理

    "data": {

        "pageNo": 1,//当前页码，TODO 改为fromTailId

        "nextPageNo": 1,//下一页的页码（当nextPageNo==pageNo时，无下一页）TODO 改为newTailId

        "transferList": [

            {

                "listcoIndustryName": "机械设备",

                "followed": false,   //当前用户是否已关注

                "followerAmount": 0,//已关注人数

                "biderAmount": 0,//已参与人数

                "id": 6,

                "listcoCode": "600031", //证券代码

                "listcoName": "三一重工",//证券名称

                "ownerId": 143,//发布人id

                "priceType": 0,//价格类型

                "transferPrice": 12,//转让价格

                "transferAmount": 23,//转让数量

                "memo": "123",//描述

                "progress": 0,

                "approveFlag": 0,

                "status": 30,

                "createTime": 1434538301000   //发布时间

            }

        ]

    }

}