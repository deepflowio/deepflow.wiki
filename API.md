## 目录

|          资源             |       操作      |     HTTP Method       |
|:-------------------------:| :-------------: | :-------------------: |
| [云平台](#domain)          | 获取全部        |[GET](#domain_GET_ALL) |
|                           | 创建单个云平台     |[GET](#domain_POST) |
|                           | 修改单个云平台     |[PATCH](#domain_PATCH) |
|                           | 删除单个云平台     |[DELETE](#domain_DELETE) |
<a name="domain"></a>
## 云平台

<a name="domain_GET_ALL"></a>
### GET

* URL:

    /v1/domains/

* filter

    |          字段   |    类型  |     支持多个       |
    |:---------------:| :-------: | :---------: |
    |lcuuid         | string     |否 |

* Response:

        {
            'OPT_STATUS': 'SUCCESS',
            'WAIT_CALLBACK': False,
            'TASK': None,
            'DESCRIPTION': '',
            'TYPE': 'dict',
            'DATA': [{
                "ID": 159,
                "NAME": "aliyun#2",
                "ICON_ID": 125,
                "DISPLAY_NAME": "aliyun#2",
                "IP": null,
                "ROLE": null,
                "TYPE": 9,
                "LCUUID": "cc78ce1d-96ce-4eb7-959d-24a1a75794dd",
                "PUBLIC_IP": null,
                "CREATED_AT": "2020-09-11 14:27:14",
                "CONFIG": "{\"region_uuid\":\"\",\"secret_id\":\"1\",\"secret_key\":\"1\",\"exclude_regions\":\"\"}",
                "ERROR_MSG": null,
                "ENABLED": 0,
                "DELETED": 0,
                "STATE": 1,
                "AZ_COUNT": 0,
                "REGION_COUNT": 0
            }]
        }

<a name="domain_POST"></a>
### POST

* URL:

    /v1/domains/

* Request：

        {
            "NAME": "aliyun#2",
            "CONFIG": {"region_uuid": "", "secret_id": "1", "secret_key": "1", "exclude_regions": ""},
            "ICON_ID": 3,
            "TYPE": 2
        }

* Response:

        {
            'OPT_STATUS': 'SUCCESS',
            'WAIT_CALLBACK': False,
            'TASK': None,
            'DESCRIPTION': '',
            'TYPE': 'dict',
            'DATA': {
                "ID": 159,
                "NAME": "aliyun#2",
                "ICON_ID": 125,
                "DISPLAY_NAME": "aliyun#2",
                "IP": null,
                "ROLE": null,
                "TYPE": 9,
                "LCUUID": "cc78ce1d-96ce-4eb7-959d-24a1a75794dd",
                "PUBLIC_IP": null,
                "CREATED_AT": "2020-09-11 14:27:14",
                "CONFIG": "{\"region_uuid\":\"\",\"secret_id\":\"1\",\"secret_key\":\"1\",\"exclude_regions\":\"\"}",
                "ERROR_MSG": null,
                "ENABLED": 0,
                "DELETED": 0,
                "STATE": 1,
                "AZ_COUNT": 0,
                "REGION_COUNT": 0
            }
        }

<a name="domain_PATCH"></a>
### PATCH

* URL:

    /v1/domains/<font color=#FF0000>{lcuuid}</font>/

* Request：

        {
            "STATE": 1,
            "CONFIG": {
                "region_uuid": "",
                "secret_id": "1",
                "secret_key": "1",
                "exclude_regions": ""
            },
            "ICON_ID": 3
        }

* Response:

        {
            'OPT_STATUS': 'SUCCESS',
            'WAIT_CALLBACK': False,
            'TASK': None,
            'DESCRIPTION': '',
            'TYPE': 'dict',
            'DATA': {
                "ID": 159,
                "NAME": "aliyun#2",
                "ICON_ID": 125,
                "DISPLAY_NAME": "aliyun#2",
                "IP": null,
                "ROLE": null,
                "TYPE": 9,
                "LCUUID": "cc78ce1d-96ce-4eb7-959d-24a1a75794dd",
                "PUBLIC_IP": null,
                "CREATED_AT": "2020-09-11 14:27:14",
                "CONFIG": {
                    "region_uuid": "",
                    "secret_id": "1",
                    "secret_key": "1",
                    "exclude_regions": ""
                },
                "ERROR_MSG": null,
                "ENABLED": 0,
                "DELETED": 0,
                "STATE": 1,
                "AZ_COUNT": 0,
                "REGION_COUNT": 0
            }
        }

<a name="domain_DELETE"></a>
### DELETE

* URL:

    /v1/domains/<font color=#FF0000>{lcuuid}</font>/

* Response:

        {
            'OPT_STATUS': 'SUCCESS',
            'WAIT_CALLBACK': False,
            'TASK': None,
            'DESCRIPTION': '',
            'TYPE': 'dict',
            'DATA': {}
        }
