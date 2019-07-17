https://blog.csdn.net/weixin_41968788/article/details/81512979
https://www.oracle.com/technetwork/developer-tools/eclipse/downloads/oepe-archive-1716547.html 12.2.1.3.0
https://blog.csdn.net/mavs41/article/details/23059847
https://www.oracle.com/webfolder/technetwork/cn/obe/11gr2_db_prod/appdev/sqldev/plsql_debug/plsql_debug_otn.htm?print=preview


*************UPDATE用*************
--org_list　に既存のデータを検索(更新用)
SELECT * FROM org_list 																
WHERE org_name like '%クラウド・テクノロジーコンサルティング事業本部%';
SELECT * FROM org_list 																
WHERE org_name like '%クラウドトランスフォーメーション部%';
--org_list　に既存のデータを検索(更新用)
SELECT * from ORG_LIST　where org_name like '%第二デザイン＆インプリメンテーション部%'　and org_id = 'HR200000040302015'
SELECT * from ORG_LIST WHERE org_name  = '第四デザイン＆インプリメンテーション部'　and org_id = 'HR200000040302025'
--org_list　に既存のデータを検索(削除用)
SELECT * from ORG_LIST WHERE org_name  = '第一デザイン＆インプリメンテーション部'
SELECT * from ORG_LIST WHERE org_name  = '第三デザイン＆インプリメンテーション部'

select * from  cost_center_list where org_id = 'CC00506325'

PRODUCT_ORG_LIST　に既存のデータを検索
SELECT * from PRODUCT_ORG_LIST WHERE org_name_short = 'TECH' 
SELECT * from PRODUCT_ORG_LIST WHERE org_name_short = 'T_CTR'

--PRODUCT_ORG_LIST 　に既存のデータを検索(削除用)
SELECT * from PRODUCT_ORG_LIST WHERE org_name_short = 'T_CA'
SELECT * from PRODUCT_ORG_LIST WHERE org_name_short = 'T_CS_DI1'
SELECT * from PRODUCT_ORG_LIST WHERE org_name_short = 'T_CS_DI3'

--PRODUCT_ORG_LIST 　に既存のデータを検索(更新用)
SELECT * from PRODUCT_ORG_LIST WHERE org_name_short = 'T_CS_DI2'
SELECT * from PRODUCT_ORG_LIST WHERE org_name_short = 'T_CS_DI4'
SORT_NUMBER更新

第二デザイン＆インテグレーション部
第二ﾃﾞｻﾞｲﾝ&ｲﾝﾃｸﾞﾚｰｼｮﾝ部
第一デザイン＆インテグレーション部
第一ﾃﾞｻﾞｲﾝ&ｲﾝﾃｸﾞﾚｰｼｮﾝ部



