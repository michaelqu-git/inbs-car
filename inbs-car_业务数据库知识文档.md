# 1 平台机构信息表（TM_ORG）
 字段名 | 数据类型 | 长度 | 必填 | 默认值 | 注释 | 索引 |
| --- | --- | --- | --- | --- | --- | --- |
| ORG_ID | VARCHAR | 20 | Y | - | 平台机构ID | PK |
| ORG_NAME | VARCHAR | 80 | N | - | 平台机构名称 | - |
| CREATED_DATETIME | DATETIME | - | N | - | 创建时间日期 | - |
| LAST_MODIFIED_DATETIME | DATETIME | - | N | - | 最后更改时间日期 | - |
| JPA_VERSION | INT | 11 | N | 0 | 乐观锁版本号 | - |


# 2 平台机构商户关系表（TM_ORG_MERCHANT）
 字段名 | 数据类型 | 长度 | 必填 | 默认值 | 注释 | 索引 |
| --- | --- | --- | --- | --- | --- | --- |
| MERCHANT_ID | VARCHAR | 20 | Y | - | 平台商户ID | PK |
| ORG_ID | VARCHAR | 20 | Y | - | 平台机构ID | - |
| CREATED_DATETIME | DATETIME | - | N | - | 创建时间日期 | - |
| LAST_MODIFIED_DATETIME | DATETIME | - | N | - | 最后更改时间日期 | - |
| JPA_VERSION | INT | 11 | N | 0 | 乐观锁版本号 | - |


# 3 平台商户信息表（TM_MERCHANT）
 字段名 | 数据类型 | 长度 | 必填 | 默认值 | 注释 | 索引 |
| --- | --- | --- | --- | --- | --- | --- |
| MERCHANT_ID | VARCHAR | 20 | Y | - | 平台商户ID | PK |
| MERCHANT_NAME | VARCHAR | 80 | N | - | 平台商户名称 | - |
| CREATED_DATETIME | DATETIME | - | N | - | 创建时间日期 | - |
| LAST_MODIFIED_DATETIME | DATETIME | - | N | - | 最后更改时间日期 | - |
| JPA_VERSION | INT | 11 | N | 0 | 乐观锁版本号 | - |


# 4 客户表（TM_NBS_CUST）
 字段名 | 数据类型 | 长度 | 必填 | 默认值 | 注释 | 索引 |
| --- | --- | --- | --- | --- | --- | --- |
| NBS_CUST_ID | VARCHAR | 20 | Y | - | NBS客户号 | PK |
| NAME | VARCHAR | 80 | N | - | 姓名 | UNIQUE(NAME, ID_TYPE, ID_NO) |
| ID_TYPE | CHAR | 2 | N | - | 证件类型 | - |
| ID_NO | VARCHAR | 30 | N | - | 证件号码 | IDX_ID_NO |
| ECIF_NO | VARCHAR | 40 | N | - | 银行客户号 | IDX_ECIF_NO |
| RESERVE1 | VARCHAR | 50 | N | - | 预留字段1 | - |
| RESERVE2 | VARCHAR | 50 | N | - | 预留字段2 | - |
| RESERVE3 | VARCHAR | 80 | N | - | 预留字段3 | - |
| BIZ_SEQ_NO | VARCHAR | 32 | N | - | - | - |
| BIZ_DATE | DATE | - | Y | - | 业务日期 | - |
| CREATED_DATETIME | DATETIME | - | Y | - | 创建时间日期 | - |
| LAST_MODIFIED_DATETIME | DATETIME | - | Y | - | 最后更改时间日期 | - |
| JPA_VERSION | INT | 11 | N | 0 | 乐观锁版本号 | - |


# 5 客户关联信息表（TM_ORG_CUST）
 字段名 | 数据类型 | 长度 | 必填 | 默认值 | 注释 | 索引 |
| --- | --- | --- | --- | --- | --- | --- |
| ID_NO | VARCHAR | 32 | Y | - | 平台客户ID | PK（复合：ID_NO,MERCHANT_ID） |
| MERCHANT_ID | VARCHAR | 20 | Y | - | 商户ID | PK（复合：ID_NO,MERCHANT_ID） |
| ORG_ID | VARCHAR | 20 | Y | - | 平台机构ID | - |
| NBS_CUST_ID | VARCHAR | 20 | N | - | NBS客户号 | IDX_ORGCUST_NBSCUSTID |
| USER_MOBILE | VARCHAR | 20 | N | - | 用户手机号 | - |
| REG_MOBILE | VARCHAR | 20 | N | - | 注册手机号 | - |
| GENDER | CHAR | 1 | N | - | 性别 | - |
| ID_NO_CITY | VARCHAR | 20 | N | - | 身份证归属城市 | - |
| PHONE_NO_CITY | VARCHAR | 20 | N | - | 手机号归属城市 | - |
| HOME_PHONE | VARCHAR | 20 | N | - | 家庭固话 | - |
| COMPANY_NAME | VARCHAR | 60 | N | - | 单位名称 | - |
| COMPANY_PHONE | VARCHAR | 20 | N | - | 单位电话 | - |
| COMPANY_ADDR | VARCHAR | 80 | N | - | 单位地址 | - |
| CONTACT_NAME | VARCHAR | 40 | N | - | 联系人名称 | - |
| CONTACT_ADDR | VARCHAR | 80 | N | - | 联系人地址 | - |
| CONTACT_ID_NO | VARCHAR | 30 | N | - | 联系人身份证号 | - |
| CONTACT_PHONE | VARCHAR | 20 | N | - | 联系人手机号 | - |
| CONTACT_RELATION | VARCHAR | 10 | N | - | 联系人关系 | - |
| RESERVE1 | VARCHAR | 50 | N | - | 预留字段1 | - |
| RESERVE2 | VARCHAR | 50 | N | - | 预留字段2 | - |
| RESERVE3 | VARCHAR | 80 | N | - | 预留字段3 | - |
| SS_AVE_AMT_MTLY | DECIMAL | 13,2 | N | - | 每月社保平均缴交金额 | - |
| SALARY_AVE_MTLY | DECIMAL | 13,2 | N | - | 每月平均工资进账流水 | - |
| HOUSE_INFO | VARCHAR | 80 | N | - | 房产信息 | - |
| MONTHLY_INCOME_RANGE | VARCHAR | 3 | N | - | 月均收入水平 | - |
| DEGREE | VARCHAR | 20 | N | - | 学历 | - |
| MARRIAGE_INFO | CHAR | 1 | N | - | 婚姻 | - |
| TITLE | VARCHAR | 20 | N | - | 职务 | - |
| OCCUPATION | VARCHAR | 60 | N | - | 职业 | - |
| INDUSTRY | VARCHAR | 60 | N | - | 行业 | - |
| DRIVER_LICENSE | VARCHAR | 30 | N | - | 驾驶证号码 | - |
| HOUSEHOLD_ADDRESS_PROVINCE | VARCHAR | 50 | N | - | 户籍所在省 | - |
| HOUSEHOLD_ADDRESS_CITY | VARCHAR | 50 | N | - | 户籍所在城市 | - |
| RESIDENCE_CITY_CODE | VARCHAR | 6 | N | - | 户籍所在城市编码 | - |
| HOUSEHOLD_ADDRESS | VARCHAR | 50 | N | - | 户籍地址 | - |
| RESIDENT_PROVINCE | VARCHAR | 50 | N | - | 居住地址（省） | - |
| RESIDENT_CITY | VARCHAR | 80 | N | - | 居住城市 | - |
| RESIDENT_AREA | VARCHAR | 50 | N | - | 居住地址（区） | - |
| RESIDENT_ADDR | VARCHAR | 80 | N | - | 居住地址 | - |
| RESIDENT_HOUSE_NUMBER | VARCHAR | 80 | N | - | 居住地址门牌号 | - |
| COMPANY_ADDR_PROVINCE | VARCHAR | 50 | N | - | 工作单位地址（省） | - |
| COMPANY_ADDR_CITY | VARCHAR | 50 | N | - | 工作单位地址（市） | - |
| COMPANY_ADDR_AREA | VARCHAR | 50 | N | - | 工作单位地址（区） | - |
| BIZ_DATE | DATE | - | N | - | 业务日期 | - |
| JPA_VERSION | INT | 11 | N | 0 | 乐观锁版本号 | - |
| CREATED_DATETIME | DATETIME | - | N | - | 创建时间日期 | - |
| LAST_MODIFIED_DATETIME | DATETIME | - | N | - | 最后更改时间日期 | IDX_LAST_MODIFIED_DATETIME |


# 6 NBS客户审批状态表（TM_NBS_CUST_SERVICE）
 字段名 | 数据类型 | 长度 | 必填 | 默认值 | 注释 | 索引 |
| --- | --- | --- | --- | --- | --- | --- |
| NBS_CUST_ID | VARCHAR | 20 | Y | - | NBS客户号 | PK（复合：NBS_CUST_ID,MERCHANT_ID,ORG_ID,PRODUCT_CD） |
| MERCHANT_ID | VARCHAR | 20 | Y | - | 商户ID | PK（复合：NBS_CUST_ID,MERCHANT_ID,ORG_ID,PRODUCT_CD） |
| ORG_ID | VARCHAR | 20 | Y | - | 平台机构ID | PK（复合：NBS_CUST_ID,MERCHANT_ID,ORG_ID,PRODUCT_CD） |
| PRODUCT_CD | VARCHAR | 8 | Y | - | 产品CD | PK（复合：NBS_CUST_ID,MERCHANT_ID,ORG_ID,PRODUCT_CD） |
| PS_CODE | VARCHAR | 8 | N | - | 产品结构代码 | - |
| BIZ_DATE | DATE | - | N | - | 业务日期 | - |
| SERVICE_STATUS | VARCHAR | 20 | N | - | 服务状态 | - |
| LAST_SERVICE_STATUS | VARCHAR | 20 | N | - | 上一服务状态 | - |
| APPLY_NO | VARCHAR | 20 | N | - | 审批申请号 | IDX_NBSCUSTSERVICE_APPLYNO |
| APPLY_BIZ_SEQ_NO | VARCHAR | 32 | N | - | 申请流水号 | - |
| APPLY_COUNT | INT | 8 | N | - | 申请次数 | - |
| APPROVE_DATE | DATE | - | N | - | 申请通过日期 | - |
| APPLY_RETURN_DATE | DATE | - | N | - | 申请结果回执日期 | - |
| APPLY_EXPIRY_DATE | DATE | - | N | - | 申请结果有效期 | - |
| APPLY_RET_CODE | VARCHAR | 20 | N | - | 申请结果系统返回码 | - |
| APPLY_RET_MSG | VARCHAR | 80 | N | - | 申请结果系统返回描述 | - |
| RET_CODE | VARCHAR | 20 | N | - | 返回码 | - |
| RET_MSG | VARCHAR | 80 | N | - | 返回消息描述 | - |
| RESERVE1 | VARCHAR | 50 | N | - | 预留字段1 | - |
| RESERVE2 | VARCHAR | 50 | N | - | 预留字段2 | - |
| RESERVE3 | VARCHAR | 80 | N | - | 预留字段3 | - |
| RESERVE4 | VARCHAR | 80 | N | - | 预留字段4 | - |
| RESERVE5 | VARCHAR | 120 | N | - | 预留字段5 | - |
| APPLY_LIMIT | DECIMAL | 13,2 | N | - | 申请额度 | - |
| RECOMMEND_LIMIT | DECIMAL | 13,2 | N | - | 推荐额度 | - |
| CREDIT_LIMIT | DECIMAL | 13,2 | N | - | 授信额度 | - |
| MIN_PAY_RATIO | VARCHAR | 50 | N | - | 最低首付比例 | - |
| MAX_CREDIT_LIMIT | VARCHAR | 50 | N | - | 最高额度上限 | - |
| MAX_LOAN_RATIO | VARCHAR | 50 | N | - | 最高贷款比例 | - |
| CHANNEL | VARCHAR | 10 | N | - | 渠道号 | - |
| BIZ_CHANNEL | VARCHAR | 20 | N | - | 业务渠道号 | - |
| CNC_CARD_NO | VARCHAR | 19 | N | - | 贷款卡号 | IDX_CNC_CARD_NO |
| CNC_SETUP_DATE | DATE | - | N | - | 开贷款户日期 | - |
| CNC_SETUP_TIME | DATETIME | - | N | - | 贷款户开户时间 | - |
| CREATED_DATETIME | DATETIME | - | N | - | 创建时间日期 | - |
| LAST_MODIFIED_DATETIME | DATETIME | - | N | - | 最后更改时间日期 | IDX_LAST_MODIFIED_DATETIME |
| JPA_VERSION | INT | 11 | N | 0 | 乐观锁版本号 | - |


# 7 客户多媒体影像件表（TM_NBS_CUST_MEDIA）
 字段名 | 数据类型 | 长度 | 必填 | 默认值 | 注释 | 索引 |
| --- | --- | --- | --- | --- | --- | --- |
| FILE_APP_NO | VARCHAR | 32 | Y | - | 文件编号 | PK |
| BIZ_SEQ_NO | VARCHAR | 32 | Y | - | 业务请求流水号 | - |
| MERCHANT_ID | VARCHAR | 20 | N | - | 平台ID号 | - |
| PRODUCT_CD | CHAR | 6 | N | - | 产品CD | - |
| PS_CODE | VARCHAR | 20 | N | - | 产品结构代码 | - |
| BIZ_SCENE | VARCHAR | 10 | Y | - | 业务场景 | - |
| CHANNEL | VARCHAR | 10 | N | - | 渠道号 | - |
| NBS_CUST_ID | VARCHAR | 20 | N | - | NBS客户号 | IDX_CUST_MEDIA_CUSTID |
| ECIF_NO | VARCHAR | 40 | N | - | Ecif客户号 | - |
| NAME | VARCHAR | 80 | N | - | 客户姓名 | - |
| ID_TYPE | CHAR | 2 | N | - | 证件类型 | - |
| ID_NO | VARCHAR | 30 | N | - | 证件号码 | - |
| FILE_ID | VARCHAR | 255 | N | - | FILE_ID | - |
| FILE_NAME | VARCHAR | 100 | N | - | 文件名称 | - |
| FILE_HASH | VARCHAR | 64 | N | - | 多媒体FILE_MD5 | - |
| FILE_EXT_TYPE | VARCHAR | 6 | N | - | 多媒体信息文件扩展类型 | - |
| FILE_TYPE | VARCHAR | 6 | N | - | 文件类型 | - |
| DATA_TYPE | VARCHAR | 20 | N | - | 文件材料类型 | - |
| AGREEMENT_NO | VARCHAR | 20 | N | - | 订单编号 | IDX_AGREEMENT_NO |
| BIZ_DATE | DATE | - | N | - | 业务日期 | IDX_BIZ_DATE |
| CREATED_DATETIME | DATETIME | - | Y | - | 创建时间 | - |
| LAST_MODIFIED_DATETIME | DATETIME | - | Y | - | 最后修改时间 | IDX_CUST_MEDIA_LAST_TIME |
| JPA_VERSION | INT | 11 | Y | - | 版本号 | - |


# 8 合同配置信息表（TM_CONTRACT_VERSION）
 字段名 | 数据类型 | 长度 | 必填 | 默认值 | 注释 | 索引 |
| --- | --- | --- | --- | --- | --- | --- |
| MERCHANT_ID | VARCHAR | 20 | Y | - | 平台商户ID | PK（复合：MERCHANT_ID,TXN_ID,CONTRACT_NAME,VERSION_NO） |
| TXN_ID | VARCHAR | 8 | Y | - | 交易码 | PK（复合：MERCHANT_ID,TXN_ID,CONTRACT_NAME,VERSION_NO） |
| CONTRACT_NAME | VARCHAR | 32 | Y | - | 合同名称 | PK（复合：MERCHANT_ID,TXN_ID,CONTRACT_NAME,VERSION_NO）、IDX_CONTRACT_NAME_VERSION |
| VERSION_NO | VARCHAR | 6 | Y | - | 版本号 | PK（复合：MERCHANT_ID,TXN_ID,CONTRACT_NAME,VERSION_NO）、IDX_CONTRACT_NAME_VERSION |
| PRODUCT_CD | VARCHAR | 100 | N | - | 产品号 | - |
| PS_CODE | VARCHAR | 100 | N | - | 产品结构编码 | - |
| CONTRACT_DESC | VARCHAR | 80 | N | - | 合同描述 | - |
| EFFECT_DATE | DATE | - | N | - | 生效日期 | - |
| DEADLINE_DATE | DATE | - | N | - | 截止日期 | - |
| MD5 | VARCHAR | 100 | N | - | MD5 | - |
| IS_EFFECTIVE | CHAR | 1 | Y | 'Y' | 是否生效 | - |
| IS_CFCA_FLAG | CHAR | 1 | N | - | 是否CFCA维护 | - |
| CFCA_BIZ_TYPE | VARCHAR | 32 | N | - | CFCA业务编码 | - |
| BIZ_TYPE | VARCHAR | 32 | N | - | 业务类型 | - |
| FILE_ID | VARCHAR | 100 | N | - | 合同文件id | - |
| FILE_HASH | VARCHAR | 100 | N | - | 合同文件hash | - |
| RESERVE1 | VARCHAR | 50 | N | - | 预留字段1 | - |
| RESERVE2 | VARCHAR | 50 | N | - | 预留字段2 | - |
| BIZ_DATE | DATE | - | N | - | 业务日期 | - |
| CREATED_DATETIME | DATETIME | - | N | - | 创建时间 | - |
| LAST_MODIFIED_DATETIME | DATETIME | - | N | - | 最后修改时间 | - |
| JPA_VERSION | INT | 11 | N | 0 | 乐观锁版本号 | - |


# 9 合同文件信息记录表（TM_CONTRACT_FILE_INFO）
 字段名 | 数据类型 | 长度 | 必填 | 默认值 | 注释 | 索引 |
| --- | --- | --- | --- | --- | --- | --- |
| BIZ_SEQ_NO | VARCHAR | 32 | Y | - | 业务流水号 | PK（复合：BIZ_SEQ_NO,SYS_SEQ_NO,CONTRACT_NAME） |
| SYS_SEQ_NO | VARCHAR | 32 | Y | - | 系统流水号 | PK（复合：BIZ_SEQ_NO,SYS_SEQ_NO,CONTRACT_NAME） |
| CONTRACT_NAME | VARCHAR | 32 | Y | - | 合同名称 | PK（复合：BIZ_SEQ_NO,SYS_SEQ_NO,CONTRACT_NAME） |
| MERCHANT_ID | VARCHAR | 20 | N | - | 平台编号 | - |
| PRODUCT_CD | VARCHAR | 10 | N | - | 产品编号 | - |
| PS_CODE | VARCHAR | 20 | N | - | 产品编码 | - |
| CONTRACT_NO | VARCHAR | 32 | N | - | 合同编号 | - |
| AGREEMENT_NO | VARCHAR | 50 | N | - | 协议号 | AGREEMENT_NO、IDX_AGR_MER_ID(AGREEMENT_NO,MERCHANT_ID) |
| CONTRACT_DESC | VARCHAR | 80 | N | - | 合同中文描述 | - |
| VERSION_NO | VARCHAR | 6 | N | - | 合同版本号 | - |
| CFCA_BIZ_TYPE | VARCHAR | 32 | N | - | CFCA业务编码 | - |
| NBS_CUST_ID | VARCHAR | 20 | N | - | NBS客户号 | IDX_NBS_CUST_ID |
| ID_NO | VARCHAR | 30 | N | - | 证件号码 | IDX_ID |
| ID_TYPE | CHAR | 2 | N | - | 证件类型 | - |
| NAME | VARCHAR | 80 | N | - | 姓名 | - |
| FILE_ID | VARCHAR | 80 | N | - | 文件ID | INDEX_FILE_ID |
| FILE_HASH | VARCHAR | 1024 | N | - | 文件hash值 | - |
| CFCA_FILE_ID | VARCHAR | 80 | N | - | 签章后文件ID | - |
| CFCA_FILE_HASH | VARCHAR | 1024 | N | - | 签章后文件HASH | - |
| DETAIL_DATA | TEXT | - | N | - | CFCA签约参数 | - |
| BIZ_DATE | DATE | - | N | - | 业务日期 | - |
| JPA_VERSION | INT | 11 | N | 0 | 乐观锁版本号 | - |
| CREATED_DATETIME | DATETIME | - | Y | - | 创建时间 | - |
| LAST_MODIFIED_DATETIME | DATETIME | - | Y | - | 最后更新时间 | - |


# 10 外部请求交易记录表（TM_TRACE_NBS）
 字段名 | 数据类型 | 长度 | 必填 | 默认值 | 注释 | 索引 |
| --- | --- | --- | --- | --- | --- | --- |
| TXN_ID | VARCHAR | 8 | Y | - | 交易码 | PK（复合：TXN_ID,MERCHANT_ID,SYS_SEQ_NO,BIZ_SEQ_NO） |
| MERCHANT_ID | VARCHAR | 20 | Y | - | 平台商户ID | PK（复合：TXN_ID,MERCHANT_ID,SYS_SEQ_NO,BIZ_SEQ_NO） |
| SYS_SEQ_NO | VARCHAR | 32 | Y | - | 系统调用流水号 | PK（复合：TXN_ID,MERCHANT_ID,SYS_SEQ_NO,BIZ_SEQ_NO） |
| BIZ_SEQ_NO | VARCHAR | 32 | Y | - | 业务流水号 | PK（复合：TXN_ID,MERCHANT_ID,SYS_SEQ_NO,BIZ_SEQ_NO）、IDX_TRACE_NBS_BIZSEQ |
| TXN_TYPE | VARCHAR | 10 | N | - | - | - |
| PRODUCT_CD | VARCHAR | 8 | N | - | 产品CD | - |
| PS_CODE | VARCHAR | 20 | N | - | PS_CODE | - |
| REQUEST_DATETIME | DATE | - | N | - | 交易日期时间 | - |
| REQ_CONTENT | TEXT | - | N | - | 请求报文 | - |
| RSP_CONTENT | MEDIUMTEXT | - | N | - | 应答报文 | - |
| RET_CODE | VARCHAR | 20 | N | - | 返回码 | - |
| RET_MSG | VARCHAR | 80 | N | - | 返回消息描述 | - |
| RESERVE1 | VARCHAR | 50 | N | - | 预留字段1 | - |
| RESERVE2 | VARCHAR | 50 | N | - | 预留字段2 | - |
| RESERVE3 | VARCHAR | 80 | N | - | 预留字段3 | - |
| ID_NO | VARCHAR | 30 | N | - | 身份证号 | IDX_ID_NO |
| CHANNEL | VARCHAR | 10 | N | - | 渠道 | - |
| IP | VARCHAR | 128 | N | - | IP | - |
| SERVICE_IP | VARCHAR | 32 | N | - | 服务器IP | - |
| COST_TIME | INT | 11 | N | - | 耗时/毫秒 | - |
| BIZ_DATE | DATE | - | N | - | 业务日期 | - |
| CREATED_DATETIME | DATETIME | - | N | - | 创建时间日期 | - |
| LAST_MODIFIED_DATETIME | DATETIME | - | N | - | 最后更改时间日期 | IDX_TRACE_NBS_MODI |
| JPA_VERSION | INT | 11 | N | 0 | 乐观锁版本号 | - |


# 11 请求下游日志表（TM_TRANS_LOG）
 字段名 | 数据类型 | 长度 | 必填 | 默认值 | 注释 | 索引 |
| --- | --- | --- | --- | --- | --- | --- |
| SYS_SEQ_NO | VARCHAR | 32 | Y | - | 系统流水号 | PK（复合：SYS_SEQ_NO,BIZ_SEQ_NO） |
| BIZ_SEQ_NO | VARCHAR | 32 | Y | - | 业务流水号 | PK（复合：SYS_SEQ_NO,BIZ_SEQ_NO） |
| MERCHANT_ID | VARCHAR | 20 | N | - | 平台商户号 | - |
| PRODUCT_CD | VARCHAR | 8 | N | - | 产品CD | - |
| ECIF_NO | VARCHAR | 40 | N | - | 银行客户号 | - |
| ID_NO | VARCHAR | 30 | N | - | 证件号码 | - |
| ID_TYPE | CHAR | 2 | N | - | 证件类型 | - |
| NAME | VARCHAR | 80 | N | - | 姓名 | - |
| TRANS_CODE | VARCHAR | 6 | N | - | 交易码 | - |
| BUSINESS_TYPE | VARCHAR | 4 | N | - | 业务类型 | - |
| TXN_STATUS | VARCHAR | 20 | N | - | 交易状态 | - |
| REQ_CONTENT | TEXT | - | N | - | 请求报文 | - |
| RSP_CONTENT | TEXT | - | N | - | 应答报文 | - |
| BIZ_DATE | DATE | - | N | - | 业务日期 | - |
| CREATED_DATETIME | DATETIME | - | N | - | 创建时间 | - |
| LAST_MODIFIED_DATETIME | DATETIME | - | N | - | 最后修改时间 | IDX_TRANS_LOG_APS_MODI |
| JPA_VERSION | INT | 11 | N | 0 | 乐观锁版本号 | - |


# 12 申请记录表（TM_APPLY_REG）
 字段名 | 数据类型 | 长度 | 必填 | 默认值 | 注释 | 索引 |
| --- | --- | --- | --- | --- | --- | --- |
| BIZ_SEQ_NO | VARCHAR | 32 | Y | - | 申请业务流水号 | PK |
| MERCHANT_ID | VARCHAR | 20 | N | - | 平台ID号 | - |
| PRODUCT_CD | VARCHAR | 6 | N | - | 产品号 | - |
| AGREEMENT_NO | VARCHAR | 32 | N | - | 订单号 | IDX_NBS_ORDER_NO |
| NBS_CUST_ID | VARCHAR | 32 | N | - | NBS客户号 | IDX_NBS_CUST_ID |
| ID_NO | VARCHAR | 20 | N | - | 身份证编号 | IDX_ID_NO |
| NAME | VARCHAR | 60 | N | - | 姓名 | - |
| APP_TYPE | VARCHAR | 12 | N | - | 操作类型 | IDX_APP_TYPE_STATUS(APP_TYPE,TXN_STATUS) |
| APP_DESC | VARCHAR | 20 | N | - | 申请操作类型描述 | - |
| TXN_STATUS | VARCHAR | 2 | N | - | 交易申请状态 | IDX_APP_TYPE_STATUS(APP_TYPE,TXN_STATUS) |
| TXN_DESC | VARCHAR | 100 | N | - | 交易申请结果描述 | - |
| CHANNEL | VARCHAR | 10 | N | - | 渠道 | - |
| KEY1 | VARCHAR | 20 | N | - | 关键字1 | - |
| KEY2 | VARCHAR | 20 | N | - | 关键字2 | - |
| KEY3 | VARCHAR | 20 | N | - | 关键字3 | - |
| KEY4 | VARCHAR | 30 | N | - | 关键字4 | - |
| APPLY_EXT_INFO | TEXT | - | N | - | 申请信息 | - |
| BIZ_DATE | DATE | - | N | - | 业务日期 | IDX_BIZ_DATE |
| LAST_MODIFIED_DATETIME | DATETIME | - | N | - | 最后修改时间 | IDX_LAST_MODIFIED_DATE |
| CREATED_DATETIME | DATETIME | - | N | - | 创建时间日期 | - |
| JPA_VERSION | INT | 11 | N | - | 乐观锁版本号 | - |

# 13 订单表（TM_AGREEMENT）
| 字段名               | 数据类型 | 长度   | 必填 | 默认值                                  | 注释                 | 索引           |
| -------------------- | -------- | ------ | ---- | --------------------------------------- | -------------------- | -------------- |
| AGREEMENT_NO         | VARCHAR  | 20     | Y    | -                                       | NBS订单号            | PK             |
| MERCHANT_ID          | VARCHAR  | 20     | Y    | -                                       | 平台商户ID           | -              |
| ORG_ID               | VARCHAR  | 20     | Y    | -                                       | 平台机构ID           | -              |
| PS_CODE              | VARCHAR  | 8      | N    | -                                       | 产品结构代码         | -              |
| PRODUCT_CD           | VARCHAR  | 8      | N    | -                                       | 产品CD               | -              |
| MER_ORDER_NO         | VARCHAR  | 20     | N    | -                                       | 商户订单号           | IDX_MER_ORDER_NO |
| NBS_CUST_ID          | VARCHAR  | 20     | N    | -                                       | NBS客户号            | INDEX_CUST_ID  |
| CNC_CARD_NO          | VARCHAR  | 19     | N    | -                                       | 贷款卡号             | IDX_AGREEMENT_CNCCARDNO |
| APP_NO               | VARCHAR  | 20     | N    | -                                       | 申请人审批编号       | -              |
| RETRIAL_APP_NO       | VARCHAR  | 20     | N    | -                                       | 复审订单审批编号     | IDX_AGREEMENT_RETRIALAPPNO |
| DEBIT_CARD_NO        | VARCHAR  | 19     | N    | -                                       | 他行借记卡号         | -              |
| WB_DEBIT_CARD_NO     | VARCHAR  | 19     | N    | -                                       | 微众银行借记卡号     | -              |
| AGREEMENT_STATUS     | VARCHAR  | 20     | N    | -                                       | 订单状态             | -              |
| NATIVE_STATUS        | CHAR     | 1      | N    | -                                       | 当前操作状态         | -              |
| LAST_AGREEMENT_STATUS | VARCHAR  | 20    | N    | -                                       | 上一订单状态         | -              |
| BILLING_CYCLE        | CHAR     | 2      | N    | -                                       | 账单周期             | -              |
| DOWN_PAYMENT         | DECIMAL  | 13,2   | N    | -                                       | 首付总金额           | -              |
| AGREEMENT_AMT        | DECIMAL  | 13,2   | N    | -                                       | 协议金额             | -              |
| INTEREST_RATE        | DECIMAL  | 15,6   | N    | -                                       | 执行利率             | -              |
| PENALTY_INTEREST_RATE | DECIMAL | 13,6   | N    | -                                       | 罚息利率             | -              |
| MASTER_CARD_FLAG     | VARCHAR  | 20     | N    | -                                       | 主还款卡标识         | -              |
| BIZ_DATE             | DATE     | -      | N    | -                                       | 业务日期             | -              |
| LOAN_INIT_TERM       | INT      | 8      | N    | -                                       | 贷款期数             | -              |
| CONTRACT_SIGNED      | CHAR     | 1      | N    | -                                       | 签约标记             | -              |
| CONTRACT_SIGNED_DATETIME | DATETIME | -    | N    | -                                       | 签约时间             | -              |
| CANCEL_DATE          | DATE     | -      | N    | -                                       | 订单撤销日期         | -              |
| AGREEMENT_PAYOUT_RSN | VARCHAR  | 32     | N    | -                                       | 订单结清原因         | -              |
| RESERVE1             | VARCHAR  | 80     | N    | -                                       | 预留字段1            | -              |
| RESERVE2             | VARCHAR  | 80     | N    | -                                       | 预留字段2            | -              |
| RESERVE3             | VARCHAR  | 80     | N    | -                                       | 预留字段3            | -              |
| RESERVE4             | VARCHAR  | 80     | N    | -                                       | 预留字段4            | -              |
| RESERVE5             | VARCHAR  | 120    | N    | -                                       | 预留字段5            | -              |
| CREATED_DATETIME     | DATETIME | -      | N    | -                                       | 创建时间日期         | -              |
| LAST_MODIFIED_DATETIME | DATETIME | -    | N    | -                                       | 最后更改时间日期     | -              |
| PARAM_VERSION        | VARCHAR  | 10     | N    | -                                       | -                    | -              |
| CONTRACT_BASE        | VARCHAR  | 1024   | N    | -                                       | 合同协议             | -              |
| JPA_VERSION          | INT      | 11     | N    | '0'                                     | 乐观锁版本号         | -              |


# 14 订单车辆信息表（TM_AGREEMENT_CAR）
| 字段名               | 数据类型 | 长度   | 必填 | 默认值                                  | 注释                 | 索引           |
| -------------------- | -------- | ------ | ---- | --------------------------------------- | -------------------- | -------------- |
| AGREEMENT_NO         | VARCHAR  | 20     | Y    | -                                       | NBS订单号            | PK             |
| IS_NEW_CAR           | CHAR     | 1      | N    | -                                       | 新旧车标识           | -              |
| VEHICLE_MODEL_ID     | VARCHAR  | 32     | N    | -                                       | 车型ID               | -              |
| CAR_MAIN_BRAND       | VARCHAR  | 30     | N    | -                                       | 车辆主品牌           | -              |
| CAR_BRAND            | VARCHAR  | 30     | N    | -                                       | 车品牌               | -              |
| SERIE                | VARCHAR  | 100    | Y    | -                                       | 车系                 | -              |
| VEHICLE_ID           | VARCHAR  | 20     | N    | -                                       | 车辆VIN              | -              |
| ENGINE_NO            | VARCHAR  | 20     | N    | -                                       | 发动机编号           | -              |
| CAR_INVOICE_PRICE    | DECIMAL  | 13,2   | N    | -                                       | 车辆发票价           | -              |
| CAR_ACTUAL_PRICE     | DECIMAL  | 13,2   | N    | -                                       | 车辆实际成交价       | -              |
| DEALER_ID            | VARCHAR  | 32     | N    | -                                       | 经销商ID             | -              |
| DEALER_NAME          | VARCHAR  | 100    | N    | -                                       | 车商名称             | -              |
| DEALER_PROV          | VARCHAR  | 20     | N    | -                                       | 车商省份             | -              |
| DEALER_CITY          | VARCHAR  | 50     | N    | -                                       | 车商城市             | -              |
| DEALER_ADDR          | VARCHAR  | 80     | N    | -                                       | 车商地址             | -              |
| DEALER_PERSON_NAME   | VARCHAR  | 30     | N    | -                                       | 车商实际控制人/联系人姓名 | -          |
| DEALER_PERSON_IDNO   | VARCHAR  | 30     | N    | -                                       | 车商实际控制人/联系人证件号 | -        |
| DEALER_PERSON_PHONE  | VARCHAR  | 20     | N    | -                                       | 车商实际控制人/联系人电话 | -        |
| SALER_INFO           | VARCHAR  | 220    | N    | -                                       | 销售人信息           | -              |
| TXN_CITY             | VARCHAR  | 50     | N    | -                                       | 交易城市             | -              |
| TXN_PROV             | VARCHAR  | 30     | N    | -                                       | 交易省份             | -              |
| RESERVE1             | VARCHAR  | 50     | N    | -                                       | 预留字段1            | -              |
| RESERVE2             | VARCHAR  | 50     | N    | -                                       | 预留字段2            | -              |
| RESERVE3             | VARCHAR  | 80     | N    | -                                       | 预留字段3            | -              |
| RESERVE4             | VARCHAR  | 80     | N    | -                                       | 预留字段4            | -              |
| RESERVE5             | VARCHAR  | 120    | N    | -                                       | 预留字段5            | -              |
| CREATED_DATETIME     | DATETIME | -      | N    | -                                       | 创建时间日期         | -              |
| LAST_MODIFIED_DATETIME | DATETIME | -    | N    | -                                       | 最后更改时间日期     | -              |
| JPA_VERSION          | INT      | 11     | N    | '0'                                     | 乐观锁版本号         | -              |


# 15 订单费用表（TM_AGREEMENT_FEELIST）
| 字段名               | 数据类型 | 长度   | 必填 | 默认值                                  | 注释                 | 索引           |
| -------------------- | -------- | ------ | ---- | --------------------------------------- | -------------------- | -------------- |
| AGREEMENT_NO         | VARCHAR  | 20     | Y    | -                                       | NBS订单号            | PK             |
| FEE_TYPE             | VARCHAR  | 20     | Y    | -                                       | 费用类型             | PK             |
| FEE_AMT              | DECIMAL  | 13,2   | N    | -                                       | 费用金额             | -              |
| FEE_RATE             | DECIMAL  | 13,6   | N    | -                                       | 费用比例             | -              |
| IS_FINANCING         | CHAR     | 2      | N    | -                                       | 是否融资             | -              |
| BIZ_DATE             | DATE     | -      | N    | -                                       | 业务日期             | -              |
| DELEGATE_STATUS      | VARCHAR  | 12     | N    | -                                       | 代付状态             | -              |
| ACCT_NO              | VARCHAR  | 32     | N    | -                                       | 收款账号             | -              |
| ACCT_NAME            | VARCHAR  | 60     | N    | -                                       | 收款账户户名         | -              |
| BRANCH_NO            | VARCHAR  | 14     | N    | -                                       | 收款账户行号         | -              |
| BRANCH_NAME          | VARCHAR  | 40     | N    | -                                       | 收款账户行名         | -              |
| CREATED_DATETIME     | DATETIME | -      | N    | -                                       | 创建时间日期         | -              |
| LAST_MODIFIED_DATETIME | DATETIME | -    | N    | -                                       | 最后更改时间日期     | -              |
| JPA_VERSION          | INT      | 11     | N    | '0'                                     | 乐观锁版本号         | -              |


# 16 订单发票信息表（TM_AGREEMENT_INVOICE）
| 字段名               | 数据类型 | 长度   | 必填 | 默认值                                  | 注释                 | 索引           |
| -------------------- | -------- | ------ | ---- | --------------------------------------- | -------------------- | -------------- |
| AGREEMENT_NO         | VARCHAR  | 20     | Y    | -                                       | NBS订单号            | PK             |
| INVOICE_TYPE         | VARCHAR  | 8      | Y    | -                                       | 发票类型             | PK             |
| INVOICE_SEQ_NO       | INT      | 11     | Y    | -                                       | 发票序号             | PK             |
| INVOICE_PRICE        | DECIMAL  | 13,2   | N    | -                                       | 发票价               | -              |
| INVOICE_DATE         | DATE     | -      | N    | -                                       | 发票日期             | -              |
| INVOICE_NO           | VARCHAR  | 40     | N    | -                                       | 发票号码（修正字段顺序） | -          |
| INVOICE_CODE         | VARCHAR  | 40     | N    | -                                       | 发票编号             | -              |
| INVOICE_PRICE_NO_TAX | DECIMAL  | 13,2   | N    | -                                       | 发票不含税价         | -              |
| BIZ_DATE             | DATE     | -      | N    | -                                       | 业务日期             | -              |
| RESERVE1             | VARCHAR  | 50     | N    | -                                       | 预留字段1            | -              |
| RESERVE2             | VARCHAR  | 50     | N    | -                                       | 预留字段2            | -              |
| RESERVE3             | VARCHAR  | 80     | N    | -                                       | 预留字段3            | -              |
| CREATED_DATETIME     | DATETIME | -      | N    | -                                       | 创建时间日期         | -              |
| LAST_MODIFIED_DATETIME | DATETIME | -    | N    | -                                       | 最后更改时间日期     | -              |
| JPA_VERSION          | INT      | 11     | N    | '0'                                     | 乐观锁版本号         | -              |


# 17 借据和订单关系表（TM_NBS_LOAN_REL）
| 字段名               | 数据类型 | 长度   | 必填 | 默认值                                  | 注释                 | 索引           |
| -------------------- | -------- | ------ | ---- | --------------------------------------- | -------------------- | -------------- |
| CNC_CARD_NO          | VARCHAR  | 24     | Y    | -                                       | CNC卡号              | PK             |
| REF_NBR              | VARCHAR  | 32     | Y    | -                                       | 参考号               | PK             |
| LOAN_RECEIPT_NBR     | VARCHAR  | 32     | N    | -                                       | 借据号               | IDX_LOAN_RECEIPT_NBR |
| DOMAIN_AGREEMENT_NO  | VARCHAR  | 64     | N    | -                                       | 领域订单号           | IDX_AGREEMENT_NO_MERGE_TYPE |
| PAY_AGREEMENT_NO     | VARCHAR  | 64     | N    | -                                       | 支付订单号           | -              |
| LOAN_MERGE_TYPE      | VARCHAR  | 16     | N    | -                                       | 领域借据类型         | IDX_AGREEMENT_NO_MERGE_TYPE |
| BIZ_DATE             | DATE     | -      | N    | -                                       | 业务日期             | IDX_BIZ_DATE   |
| MERCHANT_ID          | VARCHAR  | 20     | N    | -                                       | 商户号               | -              |
| PRODUCT_CD           | VARCHAR  | 20     | N    | -                                       | PCD                  | -              |
| ORG_ID               | VARCHAR  | 20     | N    | -                                       | orgID                | -              |
| DEL_FLAG             | VARCHAR  | 2      | N    | -                                       | 是否有效，退汇为Y 其他为N | -          |
| LOAN_PRIN            | DECIMAL  | 13,2   | N    | -                                       | 借据金额             | -              |
| LOAN_EXPIRE_DATE     | DATE     | -      | N    | -                                       | 借据到期日           | -              |
| CREATED_DATETIME     | DATETIME | -      | N    | -                                       | 创建时间             | -              |
| LAST_MODIFIED_DATETIME | DATETIME | -    | N    | -                                       | 修改时间             | IDX_LAST_MODIFIED_DATETIME |
| JPA_VERSION          | INT      | 11     | N    | -                                       | 版本号               | -              |


# 18 客户绑卡表（TM_BANK_CARD）
| 字段名               | 数据类型 | 长度   | 必填 | 默认值                                  | 注释                 | 索引           |
| -------------------- | -------- | ------ | ---- | --------------------------------------- | -------------------- | -------------- |
| DEBIT_CARD_NO        | VARCHAR  | 32     | Y    | -                                       | 借记卡号             | PK             |
| NBS_CUST_ID          | VARCHAR  | 20     | N    | -                                       | NBS客户号            | IDX_BANK_CARD_NBSCUSTID |
| CARD_NAME            | VARCHAR  | 80     | N    | -                                       | 持卡人姓名           | -              |
| CARD_BRNO            | VARCHAR  | 14     | N    | -                                       | 开户行联行号         | -              |
| CARD_BRNAME          | VARCHAR  | 40     | N    | -                                       | 开户行名             | -              |
| CARD_RESERVE_MOBILE  | VARCHAR  | 20     | N    | -                                       | 卡片预留手机号       | INDEX_CARD_RESERVE_MOBILE |
| CONTRACT_BASE        | VARCHAR  | 1024   | N    | -                                       | 合同协议             | -              |
| BIZ_DATE             | DATE     | -      | N    | -                                       | 业务日期             | -              |
| RESERVE1             | VARCHAR  | 50     | N    | -                                       | 预留字段1            | -              |
| RESERVE2             | VARCHAR  | 50     | N    | -                                       | 预留字段2            | -              |
| RESERVE3             | VARCHAR  | 80     | N    | -                                       | 预留字段3            | -              |
| CREATED_DATETIME     | DATETIME | -      | N    | -                                       | 创建时间日期         | -              |
| LAST_MODIFIED_DATETIME | DATETIME | -    | N    | -                                       | 最后更改时间日期     | -              |
| JPA_VERSION          | INT      | 11     | N    | '0'                                     | 版本号               | -              |

# 19 金融专案表（TM_FINANCE_SCHEME）
 字段名 | 数据类型 | 长度 | 必填 | 默认值 | 注释 | 索引 |
| --- | --- | --- | --- | --- | --- | --- |
| FINANCE_SCHEME_ID | VARCHAR | 100 | Y | - | 方案ID | PK |
| FINANCE_SCHEME_NAME | VARCHAR | 100 | Y | - | 方案名称 | - |
| MINIMUM_DOWNPAYMENT | DECIMAL | 13,6 | N | NULL | 最低首付比例 | - |
| REPAYMENT_METHOD | VARCHAR | 32 | Y | - | 还款方式 | - |
| TERM | INT | 8 | N | NULL | 期限 | - |
| INTEREST_RATE | DECIMAL | 13,6 | N | NULL | 利率 | - |
| EFFECTIVE_TIME | DATETIME | - | Y | CURRENT_TIMESTAMP | 方案有效期起始时间 | IDX_KEY_VALUE_ET(EFFECTIVE_TIME,EXPIRY_TIME) |
| EXPIRY_TIME | DATETIME | - | Y | CURRENT_TIMESTAMP | 方案有效期结束时间 | IDX_KEY_VALUE_ET(EFFECTIVE_TIME,EXPIRY_TIME) |
| CREATED_DATETIME | DATETIME | - | Y | CURRENT_TIMESTAMP | 创建日期 | - |
| CREATED_USER | VARCHAR | 40 | N | NULL | 创建用户 | - |
| LAST_MODIFIED_DATETIME | DATETIME | - | Y | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 最后更新时间 | IDX_KEY_VALUE_LMD |
| LAST_MODIFIED_USER | VARCHAR | 40 | N | NULL | 最后更新用户 | - |
| JPA_VERSION | INT | 11 | Y | 0 | 乐观锁版本号 | - |


# 20 金融专案费项表（TM_FINANCE_SCHEME_FEE_LIST）
 字段名 | 数据类型 | 长度 | 必填 | 默认值 | 注释 | 索引 |
| --- | --- | --- | --- | --- | --- | --- |
| FINANCE_SCHEME_ID | VARCHAR | 100 | Y | - | 方案ID | PK（复合：LOAN_SCHEME_ID,FEE_NAME） |
| FEE_NAME | VARCHAR | 100 | Y | - | 费项名称 | PK（复合：LOAN_SCHEME_ID,FEE_NAME） |
| FEE_RULE | VARCHAR | 100 | Y | - | 费项规则 | - |
| FEE_AMOUNT | DECIMAL | 15,2 | N | NULL | 费项金额 | - |
| FEE_CHATGE_TYPE | VARCHAR | 32 | Y | - | 费用收取类型 | - |
| CREATED_DATETIME | DATETIME | - | Y | CURRENT_TIMESTAMP | 创建日期 | - |
| CREATED_USER | VARCHAR | 40 | N | NULL | 创建用户 | - |
| LAST_MODIFIED_DATETIME | DATETIME | - | Y | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 最后更新时间 | IDX_KEY_VALUE_LMD |
| LAST_MODIFIED_USER | VARCHAR | 40 | N | NULL | 最后更新用户 | - |
| JPA_VERSION | INT | 11 | Y | 0 | 乐观锁版本号 | - |


# 21 金融专案-车型关系表（TM_FINANCE_SCHEME_VEHICLE_REL）
 字段名 | 数据类型 | 长度 | 必填 | 默认值 | 注释 | 索引 |
| --- | --- | --- | --- | --- | --- | --- |
| FINANCE_SCHEME_ID | VARCHAR | 100 | Y | - | 方案ID | PK（复合：LOAN_SCHEME_ID,VEHICLE_MODEL_ID） |
| VEHICLE_MODEL_ID | VARCHAR | 100 | Y | - | 费项名称 | PK（复合：LOAN_SCHEME_ID,VEHICLE_MODEL_ID） |
| CREATED_DATETIME | DATETIME | - | Y | CURRENT_TIMESTAMP | 创建日期 | - |
| CREATED_USER | VARCHAR | 40 | N | NULL | 创建用户 | - |
| LAST_MODIFIED_DATETIME | DATETIME | - | Y | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 最后更新时间 | IDX_KEY_VALUE_LMD |
| LAST_MODIFIED_USER | VARCHAR | 40 | N | NULL | 最后更新用户 | - |
| JPA_VERSION | INT | 11 | Y | 0 | 乐观锁版本号 | - |


# 22 保险方案表（TM_INSURANCE_PACKAGE）
 字段名 | 数据类型 | 长度 | 必填 | 默认值 | 注释 | 索引 |
| --- | --- | --- | --- | --- | --- | --- |
| INSURANCE_SCHEME_ID | VARCHAR | 100 | Y | - | 方案ID | PK |
| INSURANCE_PACKAGE_TYPE | VARCHAR | 100 | Y | - | 保险套餐类型 | - |
| INSURANCE_TYPE | VARCHAR | 60 | Y | - | 保险类型 VEHICLE OR LIFE | - |
| INSURANCE_PACKAGE_NAME | VARCHAR | 100 | Y | - | 保险方案名称 | - |
| INSURANCE_PACKAGE_PRICE_RULE | MEDIUMTEXT | - | N | NULL | 计价规则 | - |
| INSURANCE_PACKAGE_PRICE | DECIMAL | 15,2 | N | NULL | 价格 | - |
| ADDITIONAL_PROVISION_FEE | VARCHAR | 12 | N | NULL | 额外管理费,YES/NO | - |
| ADDITIONAL_PROVISION_FEE_PRICE | DECIMAL | 15,2 | N | NULL | 额外管理费价格 | - |
| EFFECTIVE_TIME | DATETIME | - | Y | CURRENT_TIMESTAMP | 方案有效期起始时间 | IDX_KEY_VALUE_ET(EFFECTIVE_TIME,EXPIRY_TIME) |
| EXPIRY_TIME | DATETIME | - | Y | CURRENT_TIMESTAMP | 方案有效期结束时间 | IDX_KEY_VALUE_ET(EFFECTIVE_TIME,EXPIRY_TIME) |
| CREATED_DATETIME | DATETIME | - | Y | CURRENT_TIMESTAMP | 创建日期 | - |
| CREATED_USER | VARCHAR | 40 | N | NULL | 创建用户 | IDX_KEY_VALUE_CU |
| LAST_MODIFIED_DATETIME | DATETIME | - | Y | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 最后更新时间 | IDX_KEY_VALUE_LMD |
| LAST_MODIFIED_USER | VARCHAR | 40 | N | NULL | 最后更新用户 | - |
| JPA_VERSION | INT | 11 | Y | 0 | 乐观锁版本号 | - |


# 23 保险方案-车型关系表（TM_INSURANCE_PACKAGE_VEHICLE_REL）
 字段名 | 数据类型 | 长度 | 必填 | 默认值 | 注释 | 索引 |
| --- | --- | --- | --- | --- | --- | --- |
| INSURANCE_SCHEME_ID | VARCHAR | 100 | Y | - | 方案ID | PK（复合：INSURANCE_SCHEME_ID,VEHICLE_MODEL_ID） |
| VEHICLE_MODEL_ID | VARCHAR | 100 | Y | - | 车型ID | PK（复合：INSURANCE_SCHEME_ID,VEHICLE_MODEL_ID） |
| CREATED_DATETIME | DATETIME | - | Y | CURRENT_TIMESTAMP | 创建日期 | - |
| CREATED_USER | VARCHAR | 40 | N | NULL | 创建用户 | - |
| LAST_MODIFIED_DATETIME | DATETIME | - | Y | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 最后更新时间 | IDX_KEY_VALUE_LMD |
| LAST_MODIFIED_USER | VARCHAR | 40 | N | NULL | 最后更新用户 | - |
| JPA_VERSION | INT | 11 | Y | 0 | 乐观锁版本号 | - |


# 24 车型表（TM_VEHICLE_MODELS）
 字段名 | 数据类型 | 长度 | 必填 | 默认值 | 注释 | 索引 |
| --- | --- | --- | --- | --- | --- | --- |
| VEHICLE_MODEL_ID | VARCHAR | 100 | Y | - | 车型ID | PK |
| MAIN_BRAND | VARCHAR | 100 | Y | - | 主品牌 | - |
| BRAND | VARCHAR | 100 | Y | - | 品牌 | IDX_KEY_VALUE_BRAND |
| SERIE | VARCHAR | 100 | Y | - | 车系 | - |
| MODEL_YEAR | VARCHAR | 100 | Y | - | 年份 | - |
| MSPR | DECIMAL | 15,2 | N | NULL | 官方售价 | - |
| SELECTED_FLAG | VARCHAR | 12 | N | NULL | 是否上架,ON/OFF | - |
| CREATED_DATETIME | DATETIME | - | Y | CURRENT_TIMESTAMP | 创建日期 | - |
| CREATED_USER | VARCHAR | 40 | N | NULL | 创建用户 | - |
| LAST_MODIFIED_DATETIME | DATETIME | - | Y | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 最后更新时间 | IDX_KEY_VALUE_LMD |
| LAST_MODIFIED_USER | VARCHAR | 40 | N | NULL | 最后更新用户 | - |
| JPA_VERSION | INT | 11 | Y | 0 | 乐观锁版本号 | - |


# 25 经销商信息表（TM_DEALER）
 字段名 | 数据类型 | 长度 | 必填 | 默认值 | 注释 | 索引 |
| --- | --- | --- | --- | --- | --- | --- |
| STORE_ID | VARCHAR | 100 | Y | - | 门店ID | PK |
| STORE_NAME | VARCHAR | 100 | Y | - | 门店名称 | - |
| DEALER | VARCHAR | 100 | Y | - | 品牌 | - |
| STORE_PROVINCE | VARCHAR | 100 | Y | - | 门店所在省份 | - |
| STORE_CITY | VARCHAR | 100 | Y | - | 门店所在城市 | - |
| STORE_ADDRESS | VARCHAR | 200 | N | NULL | 门店详细地址 | - |
| STORE_GPS | VARCHAR | 100 | N | NULL | 门店GPS坐标 | - |
| STORE_LICENSE_NAME | VARCHAR | 100 | N | NULL | 门店企业名称 | - |
| STORE_LICENSE_NO | VARCHAR | 100 | N | NULL | 门店工商执照号 | - |
| STORE_OWNER | VARCHAR | 100 | N | NULL | 门店法定代表人名称 | - |
| STORE_OWNER_ID | VARCHAR | 100 | N | NULL | 门店法定代表人证件号 | - |
| STORE_OWNER_PHONE | VARCHAR | 100 | N | NULL | 门店法定代表人手机号 | - |
| STORE_ACCOUNT_BANK | VARCHAR | 100 | N | NULL | 门店收款账户开户行 | - |
| STORE_ACCOUNT_NAME | VARCHAR | 100 | N | NULL | 门店收款账户名称 | - |
| STORE_ACCOUNT_NO | VARCHAR | 100 | N | NULL | 门店收款账户号 | - |
| STORE_GPS | VARCHAR | 100 | N | NULL | 门店GPS坐标 | - |
| CREATED_DATETIME | DATETIME | - | Y | CURRENT_TIMESTAMP | 创建日期 | - |
| CREATED_USER | VARCHAR | 40 | N | NULL | 创建用户 | - |
| LAST_MODIFIED_DATETIME | DATETIME | - | Y | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 最后更新时间 | IDX_KEY_VALUE_LMD |
| LAST_MODIFIED_USER | VARCHAR | 40 | N | NULL | 最后更新用户 | - |
| JPA_VERSION | INT | 11 | Y | 0 | 乐观锁版本号 | - |


# 26 经销商-品牌关系表（TM_DEALER_BRAND_REL）
 字段名 | 数据类型 | 长度 | 必填 | 默认值 | 注释 | 索引 |
| --- | --- | --- | --- | --- | --- | --- |
| STORE_ID | VARCHAR | 100 | Y | - | 方案ID | PK（复合：STORE_ID,BRAND） |
| BRAND | VARCHAR | 100 | Y | - | 车型ID | PK（复合：STORE_ID,BRAND） |
| CREATED_DATETIME | DATETIME | - | Y | CURRENT_TIMESTAMP | 创建日期 | - |
| CREATED_USER | VARCHAR | 40 | N | NULL | 创建用户 | - |
| LAST_MODIFIED_DATETIME | DATETIME | - | Y | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 最后更新时间 | IDX_KEY_VALUE_LMD |
| LAST_MODIFIED_USER | VARCHAR | 40 | N | NULL | 最后更新用户 | - |
| JPA_VERSION | INT | 11 | Y | 0 | 乐观锁版本号 | - |


# 27 经销商-角色关系表（TM_DEALER_ROLE_REL）
 字段名 | 数据类型 | 长度 | 必填 | 默认值 | 注释 | 索引 |
| --- | --- | --- | --- | --- | --- | --- |
| STORE_ID | VARCHAR | 100 | Y | - | 方案ID | PK（复合：STORE_ID,ROLES_ID） |
| ROLES_ID | VARCHAR | 100 | Y | - | 车型ID | PK（复合：STORE_ID,ROLES_ID） |
| CREATED_DATETIME | DATETIME | - | Y | CURRENT_TIMESTAMP | 创建日期 | - |
| CREATED_USER | VARCHAR | 40 | N | NULL | 创建用户 | - |
| LAST_MODIFIED_DATETIME | DATETIME | - | Y | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 最后更新时间 | IDX_KEY_VALUE_LMD |
| LAST_MODIFIED_USER | VARCHAR | 40 | N | NULL | 最后更新用户 | - |
| JPA_VERSION | INT | 11 | Y | 0 | 乐观锁版本号 | - |


# 28 角色表（TM_ROLE）
 字段名 | 数据类型 | 长度 | 必填 | 默认值 | 注释 | 索引 |
| --- | --- | --- | --- | --- | --- | --- |
| ROLE_ID | VARCHAR | 100 | Y | - | 员工编号 | PK |
| ROLES | VARCHAR | 100 | Y | - | 角色类型 | - |
| ROLE_NAME | VARCHAR | 100 | Y | - | 员工姓名 | - |
| ID_NO | VARCHAR | 100 | Y | - | 身份证号 | - |
| ROLE_PHONE | VARCHAR | 100 | Y | - | 手机号,多个|拼接 | - |
| EMAIL | VARCHAR | 100 | Y | - | 邮箱,多个|拼接 | - |
| CREATED_DATETIME | DATETIME | - | Y | CURRENT_TIMESTAMP | 创建日期 | - |
| CREATED_USER | VARCHAR | 40 | N | NULL | 创建用户 | - |
| LAST_MODIFIED_DATETIME | DATETIME | - | Y | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 最后更新时间 | IDX_KEY_VALUE_LMD |
| LAST_MODIFIED_USER | VARCHAR | 40 | N | NULL | 最后更新用户 | - |
| JPA_VERSION | INT | 11 | Y | 0 | 乐观锁版本号 | - |


# 29 金融产品方案表（TM_AUTO_LOAN_BASE_RULES）
 字段名 | 数据类型 | 长度 | 必填 | 默认值 | 注释 | 索引 |
| --- | --- | --- | --- | --- | --- | --- |
| RULE_ID | VARCHAR | 100 | Y | - | 方案ID | PK |
| APPROVAL_METHOD | VARCHAR | 100 | Y | - | 审批方式 | - |
| ROLE_NAME | VARCHAR | 100 | Y | - | 员工姓名 | - |
| REVIEW_TIME | VARCHAR | 100 | Y | - | 审核时间 | - |
| DISBURSEMENT_TIME | VARCHAR | 100 | Y | - | 放款时间 | - |
| LOAN_AMOUNT_RANGE | DECIMAL | 15,2 | N | NULL | 额度范围 | - |
| LOAN_VALIDITY_PERIOD | VARCHAR | 3 | Y | - | 额度有效期 | - |
| LOAN_TIMES | VARCHAR | 3 | Y | - | 额度次数 | - |
| VEHICLE_BASE_PRICE | DECIMAL | 15,2 | N | NULL | 车辆基数价格 | - |
| LOAN_AMOUNT | DECIMAL | 15,2 | N | NULL | 贷款金额 | - |
| REPAYMENT_METHOD | VARCHAR | 32 | Y | - | 还款方式 | - |
| RATE | DECIMAL | 13,6 | N | NULL | 手续费(利率) | - |
| MONTHLY_PAYMENT | DECIMAL | 15,2 | N | NULL | 每月还款金额 | - |
| BILLING_DATE | VARCHAR | 3 | Y | - | 账单日&还款日规则 | - |
| LATE_PAYMENT_PENALTY | VARCHAR | 100 | Y | - | 逾期罚息规则 | - |
| EARLY_SETTLEMENT | VARCHAR | 100 | Y | - | 提前结清规则 | - |
| CREATED_DATETIME | DATETIME | - | Y | CURRENT_TIMESTAMP | 创建日期 | - |
| CREATED_USER | VARCHAR | 40 | N | NULL | 创建用户 | - |
| LAST_MODIFIED_DATETIME | DATETIME | - | Y | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 最后更新时间 | IDX_KEY_VALUE_LMD |
| LAST_MODIFIED_USER | VARCHAR | 40 | N | NULL | 最后更新用户 | - |
| JPA_VERSION | INT | 11 | Y | 0 | 乐观锁版本号 | - |
