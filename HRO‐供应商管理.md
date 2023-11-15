# 分配供应商客服

***
> 接口地址/outerProvider/manage/
1. 分页查询供应商分配客服权限pageQueryPrvdAssignCSAuth
```
PD_PROVIDER_CS_AUTH 供应商客服权限表
vw_provider
sys_user_info
```
## 个人订单管理
externalEmpHireSep/
1. 接单完善查询queryExEmpOrderListForPer
```
bd_base_data 字典
bd_service_type 服务类型（代理、派遣、BPO、外包项目）
hs_emp_hire_sep 员工入离职
sl_contract 合同
bd_customer 客户
bd_employee 员工
sys_employee_info 内部员工信息
hs_subcontract 小合同
ef_receivable_frequency 账单模板收费频率
pd_ef_template 供应商帐单设置
bd_group 客户集团关系
```
2. 变更接单完善查询queryExEmpOrderListForEdit
```sl_quotation 报价单```
3. 接单方离职确认列表查询queryExEmpOrderListForSepCon
```
 hs_emp_hire_sep     员工入离职
 sl_contract         合同
 bd_customer         客户
 bd_employee         员工
 hs_subcontract      小合同
 sys_department_info 部门
 sys_employee_info   内部员工信息
 bd_group            客户集团关系
```
4. 个人订单查询getExEmployeeOrderList
```
bd_service_type 服务类型
sys_department_info 部门
sys_user_info 用户
hs_emp_hire_sep 员工入离职
hs_subcontract 小合同
bd_employee 员工
bd_customer 客户
sl_contract 合同
pd_prvd_group_relation 供应商集团与供应商关系表(1个供应商只属于一个供应商集团)
pd_provider_group 供应商集团
```
5. 变更收费模板列表queryPdFeeChangeTaskList
```
PD_FEE_CHANGE_TASK 变更收费频率模板任务表
pd_ef_template 供应商账单设置 
sys_department_info  组织
```
6. 批量导入个人订单产品/impOrderPro/sel
```IMP_ORDER_PRO 订单产品导入主表```
7. 客户端变更确认/clientAdd/queryClientOrderForAlterEx
```
pd_provider_cs_auth 供应商客服权限
sys_user_info
bd_base_data 字典
eos_emp_alter eos雇员变更表
bd_city 
bd_customer
bd_person_category 人员类别表(新)
hs_subcontract
sys_user_info      
sys_user_info      
bd_group           
bd_employee        
hs_emp_hire_sep  员工入离职  
sl_quotation    报价单  
```
## 财务管理exBill/
1. 生成账单createBill
```
调用过程prc_gen_expd_bill
```
2. 查看供应商账单日志getLogList
```
pd_ef_generate 财务生成应收主表
pd_ef_generate_detail 财务生成应收明细表
```
3. 供应商应收明细查询/账单锁定解锁删除查询/应收查询getRecListForLock
```
sys_user_info
pd_pay_detail 供应商支付明细表
ss_pay_audit  支付审核
pd_ef_bill    财务应收
sys_department_info
pd_ef_version 财务应收版本表
pd_ef_template 供应商帐单设置表
EF_BILL_DEL_INFO 账单删除审批表
```
4. 客户一次性项目合并查询getOneCharges
```
pd_ef_onecharges
```

