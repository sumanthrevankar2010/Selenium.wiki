Welcome to the Selenium wiki!
https://jira3.cerner.com/browse/ABLIPDOM-20465
SQL knowledge 
Solution knowledge
Time sheet

Logical Groupings> > > 
We cr1. eate 4 logical groups
	1. GSR – AR Entities (Balance AR and Patient AR)
	2. GSR – GL Entities (Revenue and Pay/Adj)
	3. GSR – Encounter Level Extract(Census, Coding Activity, Casemix)
	4. GSR – Variance Extract
Timezone
https://eservice.ucern.com/ResolutionDetails.aspx?NavSolRowID=1-1EULGP9
parent_entity_id=daily_encntr_bal_id
------------------------------------------------------------------------------------------------------------------------------------------------------
GL translog for the date:  GL Alias Script in CCL
free record request go
record request
(
  1 dtReq_date = dq8
) go
 
set request->dtReq_date = cnvtdate(06022017) go
 
execute pft_process_gl_translog go
commit go
commit go

------------------------------------------------------------------------------------------------------------------------------------------------------

GL Interface script:  Third Party Script in CCL
set debug = 1 go
free record request go 
record request 

( 
 1 batch_selection = vc ; This should be LOGICAL_DOMAIN_ID 
) go 
 
set request->batch_selection = " 0.00" go 
 
pft_gl_interface go
commit go
commit go
------------------------------------------------------------------------------------------------------------------------------------------------------
Logical Domain

select logical_domain_id from person where person_id=40926636 go
select logical_domain_id from prsnl where person_id=40926636 go
select * from logical_domain go
select logical_domain_id from organization where organization_id=      8086322.00 go  
select * from organization o
where o.org_name = "Analy*" 


Pending Registration Modification

set trace rdbbind go
set trace rdbdebug go
set debug=1 go
free record request go
record request
(
  1 encounterId = f8
  1 omitRebillInd   = i2
) go
 
set request->encounterId = 49586584.0 go
set debug = 1 go
 
execute afc_rm_process_reg_mods go 
------------------------------------------------------------------------------------------------------------------------------------------------------
Notify Profit = 1
Transviewer = 0

Charge posting
mcpostall person_id go

update from gl_trans_log gl set gl.gl_interface_dt_tm=cnvtdate("12092016") where gl.activity_id= 93866654.00 go 

Charge Association
https://jira2.cerner.com/browse/RCANALYTIC-7534
Extract Indicator should be 0 and Load indicator should be 1
The Charge Association Ops job EXTRACT_ID should be 0 and LOAD_ONLY should be 1 for it to function correctly.

From <https://jira2.cerner.com/browse/RCANALYTIC-7534> 


Delete script

delete from dem_xtrct_nstnc_slc_item where DEM_XTRCT_NSTNC_SLC_ITEM_ID > 0.0 go
commit go
delete from dem_xtrct_nstnc_slc where DEM_XTRCT_NSTNC_SLC_ID > 0.0 go
commit go
delete from shr_long_text where shr_long_text_id > 0.0 go
commit go
delete from rc_cln_area where rc_cln_area_id > 0.0 go
commit go
delete from DM_INFO d where d.info_domain = "PROFIT" and d.info_name = "EXTRACT_LOAD_LOCKED_IND" with nocounter go
commit go

Update the GL Translog from backend

select p.name_full_formatted,c.person_id,c.encntr_id,pc.charge_item_id,pc.pft_charge_id,pc.pft_encntr_id,pc.activity_id  
from person p, 
charge c, 
pft_charge pc 
where c.encntr_id in (46190558.00) and c.person_id = p.person_id 
and c.charge_item_id = pc.charge_item_id                                              ;take the activity and update from below query
----------------------------------------------------------------------------------------
update into gl_trans_log g 
set g.gl_interface_dt_tm = cnvtdatetime(curdate,0), 
        g.gl_status_cd = 649929.00  
where g.activity_id in (99133192 )  go  
commit go



This Query will show all active locks
select rc.gsr_entity_name,format(r.lock_dt_tm,";;q"),* from
rcr_gsr_lock_info r
,rcr_gsr_context_reltn rc
plan r where r.lock_ind = 1
join rc where rc.rcr_gsr_context_id = r.rcr_gsr_context_id
order by r.lock_dt_tm desc
 
Inactivate Locks
update from rcr_gsr_lock_info r
  set r.lock_ind = 0
where r.rcr_gsr_context_id in (
            62381637.00)

Update to NULL 

update from dem_xtrct_nstnc
set QLFCTN_CMPLTN_DT_TM = null
where dem_xtrct_nstnc_id in (         4104266.00 go

To check the dem_xtrxt id:
select * from dem_xtrct go                 ;- take the "dem_xtrct_id" from this query and copy paste the id with respective current date
;-----------------------------
select activity_tz,d.activity_dt_tm ";;q",* from dem_xtrct_nstnc d where d.dem_xtrct_id=              4057127.00 
and d.activity_tz=59
and d.activity_dt_tm <= cnvtdatetime(cnvtdate("03102019"),0)
and d.activity_dt_tm != null
order by d.activity_dt_tm desc

56216977.00 	82488
;-----------------------------------------------------------------------------------------------------
select activity_tz,d.activity_dt_tm ";;q",* from dem_xtrct_nstnc d where d.dem_xtrct_id=             4078371.00
and d.act5
RCA_EXTRACT_ENTITY_AUDIT
RCA_AUDIT_ENTITIY_EXTRACT

Clear data for Patient AR and Balance AR
select * from omf_date 
where month=09 and year=2016

delete from rc_f_daily_census r
where r.vevity_dt_nbr =      79153
delete from rc_f_daily_census_smry r
where r.activity_dt_nbr=79046

GSR Log Files
na030601:15stpdep@ip15depslr:/home/na030601> msgview
select gsr_log
dir -new
select cmb_0400
dir -new

To send charges to submitted
update into gl_trans_log gl 
 set gl_status_cd= 649929.00 
 where gl.gl_trans_log_id in (4360380 )

update from gl_trans_log g 
set g.gl_interface_dt_tm=cnvtdatetime(curdate,0)
where g.activity_id in (99139819, 99139795, 99139831,99139807) 


RCA_BUILD_ENTITY_EXTRACT
RCA_EXTRACT_ENTITIES_AUDIT
RCA_RESET_ENTITY_EXTRACT

Manually updating the date and time
select uar_get_code_display(p.value_specifier_cd),p.value,p.value_specifier_cd,*
from pft_event_params p where p.pft_event_id=31059592.00 and p.active_ind=1

GL Alias - Important
free set request go
    record request
    ( 1 objarray[1]
        2 activity_id = f8)
    go
    set request->objArray[1].activity_id =99100253.0 go 
    execute PFT_UPT_GL_TRANSLOG:dba go 


To insert a new row in dem_xtrct table
select into "noforms"
       rca.table_name
     , rca.load_status
     , rows=count(rca.rc_cln_area_id)
  from rc_cln_area rca
 where rca.rc_cln_area_id > 0.0
group by rca.table_name, rca.load_status
order by rca.table_name, rca.load_status

******INSERT INTO DEM XTRACT NSTNC*******************
 
insert into dem_xtrct_nstnc dxn
set dxn.activity_dt_tm=cnvtdatetime(cnvtdate(05272017),0)
,dxn.dem_xtrct_id=    4078371.00
,dxn.dem_xtrct_nstnc_id=seq(reference_seq, nextval)
,dxn.mill_logical_domain_id = 0.0
,dxn.activity_tz=75
,dxn.updt_applctx=reqinfo->updt_applctx
,dxn.updt_cnt=0
,dxn.updt_dt_tm=cnvtdatetime(curdate, curtime3)
,dxn.updt_id=reqinfo->updt_id
,dxn.updt_task=reqinfo->updt_task
with nocounter go 

Displays which all extracts have run till date
select pe.pft_event_id
     , pe.pft_event_name
     , event   = uar_get_code_display(cv.code_value)
     , started = format(el.start_dt_tm,"MM/DD/YYYY HH:MM:SS;;Q")
     , ended   = format(el.end_dt_tm,"MM/DD/YYYY HH:MM:SS;;Q")
     , status  = uar_get_code_display(el.pft_event_status_cd)
     , pe.pft_event_id
     , pe.logical_domain_id
     , executed_by = p.name_full_formatted
from code_value          cv
     , pft_event           pe
     , pft_event_occur_log el
     , person              p
where cv.cdf_meaning            in ("DATAEXTRACT" , "LOADREPDATA")
  and pe.pft_event_sub_type_cd   = cv.code_value
  and pe.active_ind              = TRUE
  and el.pft_event_id            = pe.pft_event_id
  and p.person_id                = el.updt_id
order by el.active_status_dt_tm desc
with maxrec=20

Patient AR Balance AR Deleate Scripts
delete from rc_af_patient_ar_balance af
  where af.rc_af_patient_ar_balance_id in 
    ( select r.rc_af_patient_ar_balance_id
        from rc_f_balance_ar r
       where r.activity_dt_nbr = 79254 ; 10292015
         and r.mill_logical_domain_id = 0.0
    )
  go
  
  delete from rc_f_balance_ar r
  where r.activity_dt_nbr =        79332
    and r.mill_logical_domain_id = 0.0
  go

  select * 
 from rc_f_balance_ar r
  where r.activity_dt_nbr =        79244

  delete from rc_f_daily_bal_ar_smry r
  where r.activity_dt_nbr =        79244; 10292015
    and r.mill_logical_domain_id = 0.0
  go 
commit go

To check which all physicians are there for the Patient
select uar_get_code_display(encntr_prsnl_r_cd), * from encntr_prsnl_reltn where encntr_id=49595016


Which all extracts have run from opsview using pft_event_id
select uar_get_code_display(p.value_specifier_cd),p.value from pft_event_params p where p.pft_event_id=58896779 and p.active_ind = 1

select cdf_meaning from code_value where code_value in (4073771,
4073772,
52868089,
52868095
)

For Data Mart Issues
select uar_get_code_display(p.value_specifier_cd),p.value,*
from pft_event_params p where p.pft_event_id=58896794 and p.active_ind=1 go

update from pft_event_params p 
set p.value = "1"
where p.value_specifier_cd=4908285.00
and p.pft_event_id=58781096
and p.active_ind=1 go 


Amount Category Range
select * from rc_d_amount_category go


This Query will show all active locks
select rc.gsr_entity_name,format(r.lock_dt_tm,";;q"),* from
rcr_gsr_lock_info r
,rcr_gsr_context_reltn rc
plan r where r.lock_ind = 1
join rc where rc.rcr_gsr_context_id = r.rcr_gsr_context_id
order by r.lock_dt_tm desc
 
Inactivate Locks
update from rcr_gsr_lock_info r
  set r.lock_ind = 0
where r.rcr_gsr_context_id in (
                 157900253.00)

select * from rc_cln_area with maxrec=100

Bad Debt Query
To check for which date the collections has been sent
select a.bad_debt_balance,a.bad_debt_dt_tm,* 
from pft_encntr a
where a.pft_encntr_id=56141424.0


Return to ccl login
Cclseclogin go


This is used to check which all orgs have access to user id and then register patients
select * from logical_domain go

select * from organization o where o.logical_domain_id=        901845.00

select * from prsnl p where p.logical_domain_id=        901845.00
36093625

update into logical_domain l set l.active_ind=1 where l.logical_domain_id=901845.00 go

How to check out .dareport and .daquery
Feature tracker->
->Packages
->Search by rev
->cllick in released in
->Bill of materials
->check out to shared location
-> change the name from .static to .dareport and 


Cycling the Server 
scp

SERVERS NEEDS TO BE CYCLED IN THIS ORDER-FOR ORGS TO REFLECT IN CONVERSATION
51,
55,
56,
331,
332,
335,
330 

servers to be cycled for charges 
330
332

command to cycle:
cycle -entry [serverno]

to check whether the sever is cycled 
server -entry [serverno]


Assign signons to application
da_updt_admin - in discern visual developer ctrl+r
Give the last name
MINEusername
GRANT
Execute

Note:
Client Account - there can be only one client account per billing entity
Non AR Account - we can have multiple accounts

Creating Non GL AR Account








Patient AR Extract - Things to check
Time zone 
DVD -> Build(Run) "rcr_dnfb_eval_extract_options" it should be set in balance level

select di.info_number,*
from dm_info di 
where di.info_domain = "DNFB_EVALUATION_LEVEL" 
  and di.info_domain_id = 0.0 ;Logical Domain ID 
  and di.info_name = "PFT_EXTRACT_PAT_AR_BAL"
Balance Level - 2



RVU - Import





How to delete rvu files
delete from pft_rvu_content where active_ind=1 go 




When Generate Claim is not opening for new billing entity








Payer price not scheduled




Drag and drop all the objects from Casemix and HIM Coding Activity class into the result objects panel and refresh the query.


 When Patient AR is failing  Due to pft_encntr - balance 

Clean_blank_encounter

select deb.active_ind, deb.active_status_dt_tm,* from daily_encntr_bal deb 
where deb.pft_encntr_id in (31013634.00,45078254.00,45081705.00)

select deb.active_ind, deb.active_status_dt_tm,* from pft_encntr deb 
where deb.pft_encntr_id in (31013634.00,45078254.00,45081705.00)



update from pft_encntr pe
	set pe.active_ind = 0
	,	pe.active_status_dt_tm = cnvtdatetime(cnvtdate("01011800"),0)
where pe.pft_encntr_id in (31013634.00,45078254.00,45081705.00)
with nocounter go
commit go


update from daily_encntr_bal deb
	set deb.active_ind = 0
	,	deb.active_status_dt_tm = cnvtdatetime(cnvtdate("01011800"),0)
where deb.pft_encntr_id in (31013634.00,45078254.00,45081705.00)
with nocounter go
commit go

update from daily_encntr_bal deb
  ,(dummyt d with seq = size(dailyEncounterRows->deb,5))
  set deb.active_status_dt_tm = cnvtdatetime(cnvtdate("01011800"),0)
plan d
join deb where deb.daily_encntr_bal_id = dailyEncounterRows->deb[d.seq].dailyEncounterBalId
with nocounter
Commit


GL Interface

set trace rdbbind go 
set trace rdbdebug go 
free set request go 
record request 
( 1 objarray[1] 
  2 activity_id = f8) 
go 
set request->objArray[1].activity_id =98734924
set debug = 1 go 
execute PFT_UPT_GL_TRANSLOG go 
commit go

Problems Generating Claim

server - 476

Corecodebuilder

In codeset 333, there should be only 1 active attenddoc 
In codeset 331, there should be only 1 active PCP
In codeset 106, there should be only 1 active Pharmacy

Claims Retail server - 636

When claim is not launching check for inactive values in the code_set 18689


Multiple Encounters while scheduling



Performing Physician Update
select c.ord_loc_cd,c.ord_phys_id,c.perf_loc_cd,c.perf_phys_id,c.verify_phys_id,* from charge c where c.person_id =43150088
;Copy paste the person id and run the query. 
select uar_get_code_display(encntr_prsnl_r_cd), * from encntr_prsnl_reltn where encntr_id= 49533512


Copy any phy id like and update using this below query, like perf_phys_id or any id.

update into charge 
set perf_phys_id =               40008250.00
where person_id =43392804.00


How to pull CR's logged from Navigator
Enter the 
Type: Defect
Solution Family: Revenue Cycle
Solution: Revenue Cycle Analytics
Reported Date: >=Enter 2015 Jan 1st 12:00 AM
And click go


Variance


To create SBET - Reference JIRA
https://jira3.cerner.com/browse/BLROPRPE-210

To check the Guarantor
Select  p.person_person_reltn_id,
uar_get_code_display(p.person_reltn_cd),* 
from person_person_reltn p 
where p.person_id=3292003.00

When adjustment is not posting  - after this cycle 476/475 (Transaction server)


Contractual Variance 


Charges for preveious month


Time Zone Query - 75 - 59
select datetimezonebyindex(75),curtimezone from dual 

select datetimezonebyname("US/Alaska"),datetimezonebyname("America/Anchorage") from dual
select datetimezonebyindex(32) from dual 

https://eservice.ucern.com/ResolutionDetails.aspx?NavSolRowID=1-1EULGP9


How to check yout data qualifies for extract
;Enter the person last name key and name_first_key
select p.name_full_formatted,p.* from person p where p.name_last_key='USS'and p.name_first_key='RECLASSIFICATION9';

 ;Enter the person id from person table and get encounter id and paste it here below
select e.ENCNTR_TYPE_CD,e.* from encounter e where e.person_id=3295961.00 go

;Paste the encounter id and paste it below and get the PFT_ENCNTR_ID
select * from pft_encntr pe where pe.encntr_id=2846022.00 go
 
;Paste the PFT_ENCNTR_ID in both the below scripts
select * from pft_charge pc where pc.PFT_ENCNTR_ID IN(3701950.00) go
SELECT * FROM PFT_TRANS_RELTN pt where pt.PARENT_ENTITY_ID IN(3701950.00) go;parent_entity_id is pft_encntr_id
 
;Get the ACTIVITY_ID from above script and paste it in this below script 
select gt.ACTIVITY_ID,gt.GL_TRANS_LOG_ID,gt.*
from gl_trans_log gt,code_value cv where cv.CODE_VALUE=gt.acct_type_cd 
and gt.ACTIVITY_ID IN(4357964.00) go


Turn On UTC
In Surround Main Screen (not CCL)
type: export DATE_MODE=UTC (hit enter)
type: env (to ensure that it was entered correctly)

From <https://wiki.ucern.com/display/associates/Josh+Barber%27s+Helpful+Information> 


1) Log into CCL and type:
set trace backdoor p30ins go
create ccluser SK029458 to dba go

From <https://wiki.ucern.com/display/associates/Josh+Barber%27s+Helpful+Information> 


RTL Logging
Scp>modify 55 –prop “startup script”=debug
Run Extract and Load
ccl -> cclsrv go

In filezilla - RTL logs u get it there
Remote Site: /cerner/d_15stpdep/ccluserdir 


modify 400 -prop "startup script=debug"
modify 400 -prop "loglevel=4"


KILL 400 instances and start all again

Startup=" "


Variance Qualification Query

select sp.mill_person_id,sp.person_full_name,rc.shr_d_patient_id,rc.rc_f_var_claim_smry_id,rc.activity_dt_nbr,rc.* from 
RC_F_VAR_CLAIM_SMRY rc,shr_d_person sp where
rc.shr_d_patient_id=sp.shr_d_person_id and rc.activity_dt_nbr in (       79361);

select sp.mill_person_id,sp.person_full_name,rc.shr_d_patient_id,rc.rc_f_var_line_item_smry_id,rc.activity_dt_nbr,rc.* from 
RC_F_VAR_LINE_ITEM_SMRY rc,shr_d_person sp where
rc.shr_d_patient_id=sp.shr_d_person_id and rc.activity_dt_nbr in (       79361);



Transaction Clean up 
select * from  person p where p.name_full_formatted="hzdself, dsf*"
select * from shr_d_person p where p.mill_person_id=     43321342.00; 43397672.00 ;    25330756.00

SELECT
	r.rc_d_transaction_type_id
	, s.person_full_name
	, s.shr_d_person_id

FROM
	rc_f_revenue   r
	, shr_d_person   s
	, person   p
plan r where r.activity_dt_nbr between 79320 and 79350
join s where s.shr_d_person_id = r.shr_d_person_id
join p where p.person_id = s.mill_person_id and p.name_full_formatted="sr, *"

select * from omf_date where month = 3 and year = 2017



select e.rc_d_health_plan_id,e.rc_d_transaction_type_id,* from rc_f_revenue e where e.shr_d_person_id=       25248763.00
select e.rc_d_transaction_type_id,e.rc_f_cash_id,* from rc_f_cash e where e.shr_d_person_id=        25248763.00
select e.rc_d_transaction_type_id,* from rc_f_adjustment e where e.shr_d_person_id=              25248763.00


select e.rc_d_transaction_type_id,* from rc_f_monthly_trans_smry e where e.rc_d_transaction_type_id=2427913705.00 and 
e.shr_d_month_id=04


update into rc_f_cash
set rc_d_transaction_type_id=0
where shr_d_person_id=       25248763.00


select count(*) from rc_f_monthly_trans_smry r
where r.shr_d_month_id = 3 and r.activity_year=2017
and r.rc_d_transaction_type_id=0

/*RC_F_MONTHLY_TRANS_SMRY_ID
             2430279813.00
             2430279975.00,
             2430279977.00,
             2430279979.00,
             2430280009.00,
             2439798629.00,
             2439798647.00,
             2439798650.0

RVU Modifiers

select *
from 
     charge_mod     cm
    , code_value     cv
    , nomenclature   nom

   where cm.charge_item_id           IN ( 2283373568,2283373611)
            and cm.field2_id                in(1,2,3,4)
            and cm.active_ind               = 1
AND   cv.code_value               = cm.field1_id
            and cv.code_set                 = 14002
            and cv.cdf_meaning              = "MODIFIER"
AND nom.source_identifier       = cm.field6
            and nom.principle_type_cd       = 1259
            and nom.active_ind              = TRUE
            and nom.beg_effective_dt_tm    <= cnvtdatetime(cnvtdate(04172017), 235959)
            and nom.end_effective_dt_tm    >  cnvtdatetime(cnvtdate(04172017), 235959)
order by cm.charge_item_id,nom.source_vocabulary_cd,cm.field2_id


select * from code_value cv where cv.cdf_meaning in('MODIFIER')

If you want to make the activity date time as 00:00:00
update into charge
set activity_dt_tm=cnvtdatetime(cnvtdate("04272017"),133000)
where charge_item_id=2283472894
; do not changge the 133000, change the date and charge item id


Pending Reg Mod - Encounter id
set trace rdbbind go
set trace rdbdebug go
set debug=1 go
free record request go
record request
(
  1 encounterId = f8
  1 omitRebillInd   = i2
) go
set request->encounterId = 49590988.0 go
set debug = 1 go
execute afc_rm_process_reg_mods go 



free record request go
record request
(
 1 dtReq_date = dq8
 1 objArray[1]
   2 activity_id = f8
) go
set debug = 1 go
set request->dtreq_date = cnvtdatetime(curdate,curtime3) go
set request->objArray[1].activity_id =99139304.0  go ; transaction
execute pft_upt_gl_translog go
commit go 


(99139354, 99139304, 99139366, 99139292)
Sr,a1
Take 1st one 
99139134
99139118
99139116


update from gl_trans_log g 
set g.gl_interface_dt_tm=cnvtdatetime(curdate,0), g.gl_status_cd=649929.00
where g.activity_id in (99139116, 99139118, 99139134, 99139136) go

update from gl_trans_log g 
set g.gl_interface_dt_tm=cnvtdatetime(curdate,0), g.gl_status_cd=649929.00
where g.activity_id in (99139883, 99139881, 99139852, 99139850) go

(99139883, 99139881, 99139852, 99139850) sr,a2


Non AR Qual  - Interface is a must
select *
from account acc,
     gl_trans_log gtl,
     pft_trans_reltn ptr
plan gtl where gtl.activity_dt_tm between cnvtdatetime(cnvtdate(05312017),0)
                                      and cnvtdatetime(cnvtdate(05312017),235959)
           and gtl.gl_interface_dt_tm+0    !=  NULL
           and gtl.acct_type_cd             =       662345.00
join ptr where ptr.activity_id              =  gtl.activity_id
           and ptr.trans_type_cd in (      10982.00,      10978.00)
           and ptr.active_ind               =  1
           and ptr.parent_entity_name       =  "ACCOUNT"
join acc where acc.acct_id                  =  ptr.parent_entity_id
           and acc.active_ind               =  1
           and acc.acct_type_cd             =       662345.00


update into gl_trans_log g
set g.gl_interface_dt_tm=cnvtdatetime(curdate,0),
g.gl_status_cd = 649929.00
where g.activity_id in
 (1757803.00,
    1758060.00,
    1758460.00,
    1758459.00,
    1758709.00,
    1758708.00,
    1758758.00,
    1758759.00,
    1758833.00,
    1758834.00,
    1759010.00,
    1759011.00)
go
commit go

select gtl.gl_interface_dt_tm,gtl.activity_id,*
from account acc,
     gl_trans_log gtl,
     pft_trans_reltn ptr
plan gtl where gtl.activity_dt_tm between cnvtdatetime(cnvtdate(05312017),0)
                                      and cnvtdatetime(cnvtdate(05312017),235959)
           ;and gtl.gl_interface_dt_tm+0    !=  NULL
           and gtl.acct_type_cd             =       662345.00
join ptr where ptr.activity_id              =  gtl.activity_id
           and ptr.trans_type_cd in (      10982.00,      10978.00)
           and ptr.active_ind               =  1
           and ptr.parent_entity_name       =  "ACCOUNT"
join acc where acc.acct_id                  =  ptr.parent_entity_id
           and acc.active_ind               =  1
           and acc.acct_type_cd             =       662345.00



