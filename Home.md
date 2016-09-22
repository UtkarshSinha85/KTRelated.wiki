Producer Directory- KT
==========================
Focus areas
1) PDMF 
	a) LAAU Tool
2) PDServices
3) PDBatch
4) PAIS


PDMF
========
1) Primary Data
2) Compensation Data- Comes from BAES, location id, etc
3) Label & Role - Business logic
4) License & Appointment - MASL, STCA etc, used mainly for validation when broker want to sell product
5) Diary- events
6) Training - Certification details
7) Medicare Hierarchy - Medicare products means senior citizen products, special training needed to sell medicare products, Hierarchy concepts like TOH,COP, package code
8) Individual Data- Commission pay details , GA details, exception details etc
9) Laau Tool (Seperate Tool)





Upstream and Downstreams
=============================
UP -> GIS , AHIP , NMF (All are vendors companies) , CMS
			STS - Internal aplication, Internal Hierarchy Details(what we see in LAAU Tool)
			BAES - Location ID (Compensation Data Tab in PDMF)
			ICS - Internal Hierachy (no much imp)

DOWN --> BAES (Bank Information)- PDservice
				IPS/IPS/QRS - Demographics Details, relationship details (Job), Uses some service also to get details.
				Salesweb - Some tools use PD database
				PW - uses PD database
				COMETS (Letter Printing task)
				PBOB- PD load into PBOB database, demographics data
				Coventry (uses PD services)
				Bswift (new created)
				
Other interactions:- (both way)
			NIPR - for License info
			Reged - For appointment info
			CitiBank - Prenote Job - Account Number verification Purpose
			

Direct users of application
=========================================
PDMF - Diana and her Team for making updates, approving license/appt., view reports
Medicare part of PDMF-  Josh and Team, approves hierachy/expires etc , view reports
Ward Lori - Commission Pay part only
LAAU Tool- Managers and Delegates uses to attest, once in two month
Pais- Almost sunset, Only Diana uses for PDB reconcialiation.
PDService- Many applications, mainly IPS, QPS, BAES, PBOB, eBusiness, Coventry etc



Known Issues:-
=======================
1) Commission Payee related Jobs:- (Contact person-  Ward, Lori)
		U1PDD147 (broker to GA crosswalk) DS job  - Process a file broker_to_ga.csv  [details appera in 'broker to Ga' tab under 'Individual']
		U1PDD148 (Commssion Exception crosswalk) DS Job - Process a file commission_exception.csv  [details appera in 'commission_exception' tab under 'Individual']
		U1PDD155 (Commission Payee Job) Java Job - This job gets triggered based on some certain events and calculates the final Commssion Payee.
			Issue comes like, tab does not get updated properly or is blank (its should be defaulted to 'me') [RCA not done, we generally run one shot]
			gpdw.COMPAYABLE [table]
			
2) Duplicate Address - one entity should have only 1 Business address active. if any way duplicate exists then it might lead to issue in multple places(PDService, Salesweb L&A Tool)
	[We have fixed this SR A2234-1179(prevent dup from PDMF front end) , A1348-1220 (PW UI) , A2234-1225 (NMF job)]
	 SO THIS SHOULD NOT BE ISSUE NOW
	 
3) Deletion/Termination Job - Entity can be marked for deletion/termination from UI. Then those are deleted/terminated by job U1PRD001
		Issue was there like entities are not getting deleted from entity table because some child tables are not deleted prior to that.
		 We fixed this throughh A2234-1187
		 SO THIS SHOULD NOT BE ISSUE NOW
		 
4) Medicare Hierarchy - [Contact person -  Supan, Joshua <jxsupan@aetna.com>]
	2 tabs in PDMF - "Inactivate Hierarchy"  ,  'Hierarchy Details Queue'
	"Inactivate Hierarchy" -  To terminate the hierarchy for any particualar broker, this tab is used.(TOH cannot be terminated from UI)
	Hierarchy details queue - The brokers which are loaded through job (U1PDD125) displayed here, it is table gpdw.SHIER (staging table) Business can approve/reject records.
	Currently there is no functionlity to add/delete hierachy from UI, development scope is present in this area.
	
5) Types of Broker in PDMF
		select distinct(type) from gpdw.entity with ur;
		Most commonly we know, IPROD , OPROD, ORGLOC(it must be related to some OPROD, TIN is not mandatory), EMPSALES (Internal to aetna  with Aetna ID) 
		Producer World related
		ORG ASS- Organization Associate (Brokers without L&A, must be related to a firm). Used PW tables.

5) PW ID - this field comes from LDAP repository (LDAP is place where userid and password are stored)


6) U1PDD004 abend - This Job some times fails becz multiple AHIP Files are Present in the INPUT Folder . In such cases we merge the both files and Re run the Job .
 Also sometime Job doesnot fails in Zeke and is unable to Process all the records , usually this happens due to invalid email address or any other record  issue . we need to correct that record and process the file again


Batch
======
GIS
NIPR
NMF
Prenote
Broker Load
Reged
Term/delete Job
Cert load


		 
=======================================================================


LAAU
============

This is a tool used by Managers and their delegates for attestation purpose.
You can open this by login into Salesweb-->Licensing & Appointment Attestation   if you have the access, you can view the link.

Direct link:-
==============
https://aetnet.aetna.com/PDMF/loginController.do?actionKey=determineApplication

Note: The direct link will open your roster. (Since you don't have any brokers working under you, the page would be blank)


Backdoor URL:-
================

By this URL, we can proxy any other aetna id and open his/her rosters (just change the Aetna ID on the URL).  But do not try to do any update using this.

https://aetnet.aetna.com/PDMF/loginController.do?actionKey=determineApplication&aet_user=A794354&pdmf_bd=true

https://dev3aetnet.aetna.com/PDMF/loginController.do?actionKey=determineApplication&aet_user=A488731&pdmf_bd=true

https://qa3aetnet.aetna.com/PDMF/loginController.do?actionKey=determineApplication&aet_user=A488731&pdmf_bd=true


Attestation process start every 5th of alternate month starting from Jan.
Data is loaded from STS. It will be loaded in 'mmyyyy' like 092016, 112016 and so on

Main table is gpdw.SLSHIR. It is kind of staging table, data is loaded here.
Here you can see the Hierarchy details, who is in L1, L2 L3 etc levels.

Delegates:- These are persons who can do the attestation on behalf of other managers who probably do not have time for these stuffs.
===========

You can get the deletes details in gpdw.dlgtn table.

other tables are :-
gpdw.atrostgrp  - see the rosters under any Aetna ID
gpdw.atmthros - see the L&A details for any Aetna ID
gpdw.slsrpusr  - see the Level for any monthyear for the aetna id.



Known issue:-
===========
There is a SR for this. More details refer the SR A2234-1236
issue:-
------
When any manager has one roster with only one L&A details on any page, then for that page the manager or his/her delegate cannot save any changes. 
And without saving the changes, the rosters cannot be submitted.


workaround:-
----------
we need to break the attestation process for such users such that they dont end with up 1 roster in any page.
suppose a user has 11 rosters so it will be shown as 5, 5, 1 on consecutive pages.
For this user we can break the rosters into (9 +2) rosters by updating DB.
So first time there will be 9 rosters shown as 5+4, then 2 rosters shown on single page.
refer ticket# TASK0180418 for db update queries. 


====below are some sqls for help=======

update gpdw.dlgtn set SLSHIER_DLGTN_AETNA_ID='A794354'
where SLSHIER_PARENT_AETNA_ID='A488731' 

select * from gpdw.dlgtn where SLSHIER_PARENT_AETNA_ID='A488731'
--with ur;

--update gpdw.dlgtn set SLSHIER_PARENT_AETNA_ID='A488731' where SLSHIER_DLGTN_AETNA_ID='N628259' with ur;

select * from gpdw.entity where entity_key=108024;
select * from gpdw.entity where AETNA_ID='A184298' with ur;

select * from gpdw.entity where AETNA_ID like 'N%';
update gpdw.entity set AETNA_ID='A203299' where entity_key=33009;

select * from  gpdw.slshier 
where SLSHIER_TOP1AETNA_ID='A184298' and 1104=SLSHIER_ID with ur;

select * from  gpdw.slshier 
where SLSHIER_TOP2AETNA_ID='A488731' and SLSHIER_MTHYR_NO='052014';--SLSHIER_TOP1AETNA_ID not in ('A203299','A462417',
--'A169997','A791808','A767152','A660503','A709812','A184298','A460689','A246912','A724425',
--'A691524','A214070','A167858','A184320');

select * from  gpdw.atrostgrp where SLSHIER_MTHYR_NO='042014' with ur;

update gpdw.slshier set SLSHIER_MTHYR_NO='052014' where SLSHIER_TOP2AETNA_ID='A488731' 
and SLSHIER_MTHYR_NO='042014';

update gpdw.atrostgrp set SLSHIER_MTHYR_NO='052014' where SLSHIER_MTHYR_NO='042014' with ur;

update gpdw.slshier set SLSHIER_TOP2AETNA_ID='A488731', SLSHIER_MTHYR_NO='042014',
SLSHIER_TOP2START_DATE='2008-01-01 00:00:00.0' , SLSHIER_TOP2END_DT='9999-12-31 00:00:00.0',
SLSHIER_TOP2SLSPOS_NO=10829
where SLSHIER_TOP1AETNA_ID='A184320' and 1104=SLSHIER_ID with ur;

update gpdw.slshier set SLSHIER_MTHYR_NO='042014' where SLSHIER_ID=486
and SLSHIER_MTHYR_NO='042012';

update gpdw.slshier set SLSHIER_TOP1AETNA_ID='N049366' where SLSHIER_ID=486
and SLSHIER_MTHYR_NO='042012';


update gpdw.atrostgrp set SLSHIER_MTHYR_NO='042014',SLSHIER_AETNA_ID='A184298', ENTITY_NPN_REF_NO='1025847'
--select * from  gpdw.atrostgrp --where SLSHIER_MTHYR_NO='042014' and SLSHIER_AETNA_ID='A184320'
where /*SLSHIER_AETNA_ID='A462417' and */92315=ATROSTGRP_CD with ur;
select ATROSTGRP_CD from gpdw.atmthros  group by ATROSTGRP_CD having count(*) > 150 with ur;
select * from gpdw.atmthros where ATROSTGRP_CD=92315 order by AGREEMENT_STATE_CD ;
update gpdw.atmthros  set ENTITY_KEY=107981 where ATROSTGRP_CD=92315;
select * from gpdw.slsrpusr  where SLSHIER_AETNA_ID='A176494' 
and SLSHIER_MTHYR_NO='042014'
with ur;
update gpdw.slsrpusr set SLSHIER_MTHYR_NO='052014' where SLSHIER_AETNA_ID='A176494' 
and SLSHIER_MTHYR_NO='062012'
with ur;


