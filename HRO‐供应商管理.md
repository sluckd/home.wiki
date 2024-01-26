# 分配供应商客服

***
> 接口地址/outerProvider/manage/
1. 分页查询供应商分配客服权限pageQueryPrvdAssignCSAuth
```
PD_PROVIDER_CS_AUTH 供应商客服权限表
vw_provider
sys_user_info
```
# 个人订单管理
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
# 财务管理exBill/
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

# 支付管理/providerPay/
1. 支付申请
2. 支付汇总查询pageQueryPaySummary
```
sys_department_info
pd_provider_group 供应商集团
vw_provider
ss_group 社保组表
bd_emp_maintain 用工方维护表
bd_customer
bd_base_data
sys_user_info
wfl_process_ins
bd_file_info
pd_prvd_group_relation
sys_branch_title 分公司抬头表
ss_pay_audit 支付审核表
PD_DYN_DATA 动态数据表
PD_PAY_DETAIL 供应商支付明细表
```
3. 支付查询pageQueryPayItem
```
sys_department_info
pd_provider_group
vw_provider
ss_group
bd_emp_maintain
bd_customer
bd_base_data
sys_user_info
wfl_process_ins
bd_file_info
pd_dyn_data
sys_user_role_relation
sys_user_department_relation
sys_role
pd_prvd_group_relation
sys_branch_title
ss_pay_audit
pd_pay_item 供应商支付付款子项表
```
4. 支付明细查询queryPrvdPayDetail
```
pd_ef_detail 财务应收明细表
pd_ef_bill 财务应收表
bd_employee 
ss_group 社保组表
bd_product 产品
sys_department_info 
bd_customer 
ss_pay_audit 支付审核
pd_pay_detail 供应商支付明细表
sys_user_info
```
5. 档案外部供应商支付postPayApprove
* 添加支付主记录 SS_PAY_AUDIT
* 插入支付明细 pd_pay_detail pd_dyn_data
* 插入派单地批次 pd_pay_item pd_dyn_data
* 汇总更新支付主表申请金额 ss_pay_audit
* 启动支付流程 开启流程PdPay
* 更新状态SS_PAY_AUDIT
6.档案外部供应商支付查询
selectFilePayOfAssignerProvider
```
sys_department_info
pd_provider_group
vw_provider
ss_group
bd_emp_maintain
bd_customer
bd_base_data
sys_user_info
wfl_process_ins
bd_file_info
pd_prvd_group_relation
sys_branch_title
ss_pay_audit
PD_DYN_DATA
```
> 导出网银模板exportBankTemplate
7.残疾保障金外部供应商支付
/filePay
* 提交支付审批/postPayApprove
```
SS_PAY_AUDIT 支付审核表
pd_pay_file_emp_snap 档案支付明细快照表(雇员) SNAP=Snapshot
pd_pay_file_cust_snap 档案支付明细快照表(客户)SNAP=Snapshot
PRC_SS_PAY_ADD_ITEM 存储过程（根据支付主记录按照派单地分拆记录合并插入到 派单地子表）
```
8.残疾保障金外部供应商支付查询
/filePay/selectFilePayOfAssignerProvider
```
ss_pay_audit 支付审核表
pd_pay_item 供应商支付付款子项表
pd_dyn_data 动态表数据
```
9.残疾保障金外部供应商支付汇总查询
providerPay/pageQueryPaySummary
```
ss_pay_audit
PD_PAY_DETAIL
PD_DYN_DATA
```
10.残疾保障金数据维护
/disabilityImp/getDisabilityImp
```
pd_disability_imp  残疾保障金维护数据表
hs_emp_hire_sep  员工入离职表
bd_employee 员工表       
bd_customer        
hs_subcontract 小合同表     
sys_department_info
```
# 外部供应商维护
/provider/list
```
sys_department_info
```
# 供应商集团设置
outerProvider/manage/provider/group/list
```
PD_PROVIDER_GROUP 供应商集团表
```
# 供应商集团合同维护
/providerContract/list
```
pd_provider_group_contract 集团供应商合同信息维护
pd_provider_group 供应商集团表
wfl_process_ins 流程实例表
```
# 供应商报表
```
两个导出Excel的菜单
```
# 供应商工资
* 支付查询
supplierTask/getSupplierTaskPage
```
pp_withhold_agent 扣缴义务人维护表
ss_pay_detail 支付明细表
wg_data WG_薪资数据表
SS_PAY_AUDIT 支付审核表
wg_pay_batch 薪资发放批次
wg_supplier_pay 供应商支付主表
bd_customer 
pd_prvd_group_relation 供应商集团与供应商关系表(1个供应商只属于一个供应商集团)
pd_provider_group 供应商集团表
SYS_USER_INFO
sys_department_info
```
* 未支付查询
supplierTask/queryWageSupplierNonPay
```
ss_pay_detail 支付明细表
WG_SUPPLIER_PAY 供应商支付主表
sys_department_info 
sys_branch_title
pp_withhold_agent 扣缴义务人维护表
bd_base_data
WG_SUPPLIER_PAY 供应商支付主表
wg_pay_batch 薪资发放批次
ss_pay_audit 支付审核表
BD_CUSTOMER 
```
