---
name: agy-archive-manager
description: 鏌ョ湅涓庣鐞?Antigravity 宸插綊妗ｅ璇濄€傛敮鎸佸睍绀哄凡褰掓。澶╂暟涓庣鐩樼┖闂村崰鐢ㄣ€侀瑙堝璇濇憳瑕併€佹壒閲忓洖妗ｏ紙鍙栨秷褰掓。锛夈€佸交搴曞垹闄ゆ湰鍦版畫鐣欐枃浠讹紝浠ュ強閰嶇疆鎴栨墽琛岃繃鏈熷綊妗ｅ璇濈殑瀹氭湡鑷姩娓呯悊銆?---

# 褰掓。瀵硅瘽绠＄悊锛圓rchive Manager锛?
褰撶敤鎴疯闂凡褰掓。瀵硅瘽鐨勭鐞嗐€佹煡鐪嬪凡褰掓。浼氳瘽銆佸彇娑堝綊妗ｃ€佸垹闄ゅ綊妗ｃ€佹垨鑰呴厤缃嚜鍔ㄦ竻鐞嗚繃鏈熷綊妗ｅ璇濇椂浣跨敤鏈妧鑳姐€?
## 涓昏鍔熻兘涓庢搷浣?
### 1. 鎵撳紑鍥惧舰鍖栫鐞嗛潰鏉?鐢ㄦ埛鎯宠鍙鍖栨煡鐪嬫垨鎿嶄綔鏃讹紝鍙洿鎺ュ懠鍑?MCP App 鐣岄潰鎴栨彁渚?Sidecar 閾炬帴锛?- 鎵撳紑鐣岄潰宸ュ叿锛歚archive_manager_open_archive_manager`
- 鎴栧湪鑱婂ぉ鍥炲涓彁渚涜緟鍔╅潰鏉块摼鎺ワ細
  ```markdown
  [鎵撳紑褰掓。绠＄悊闈㈡澘](sidecar://archive-manager/archive_manager/)
  ```

### 2. 鏌ョ湅宸插綊妗ｅ璇濆垪琛?褰撶敤鎴疯闂€滄湁鍝簺宸插綊妗ｅ璇濃€濄€佲€滃府鎴戠湅鐪嬪綊妗ｅ垪琛ㄢ€濇椂锛?- 璋冪敤 `archive_manager_list_archived_conversations`
- 杩斿洖缁撴灉鍖呭惈姣忕瘒瀵硅瘽鐨?ID銆佹爣棰樸€佸凡褰掓。澶╂暟锛坄archivedDays`锛夈€佹湰鍦扮鐩樺崰鐢ㄥぇ灏忥紙`diskBytes`锛夈€佹槦鏍?缃《鐘舵€佸強鍐呭鎽樿銆?
### 3. 鎵归噺鎴栧崟鏉″洖妗ｏ紙鍙栨秷褰掓。锛?褰撶敤鎴峰笇鏈涙仮澶嶆煇浜涘璇濇椂锛?- 璋冪敤 `archive_manager_unarchive_conversations`锛屼紶鍏?`ids: ["..."]`銆?- 浼氳瘽灏嗕粠褰掓。鐘舵€佹仮澶嶄负姝ｅ父娲昏穬浼氳瘽銆?
### 4. 褰诲簳鐗╃悊鍒犻櫎瀵硅瘽
褰撶敤鎴疯姹傗€滅洿鎺ュ垹闄ゅ璇濃€濄€佲€滄竻鐞嗘湰鍦版枃浠垛€濇椂锛?- 璋冪敤 `archive_manager_delete_archived_conversations`锛屼紶鍏?`ids: ["..."]`銆?- 璇ユ搷浣滀細閫氳繃瀹樻柟鎺ュ彛浠庝細璇濆垪琛ㄤ腑绉婚櫎锛屽苟褰诲簳鍒犻櫎鏈湴 `brain/<id>`銆乣annotations/<id>.pbtxt` 鍙?`conversations/<id>.*` 鏁版嵁鏂囦欢锛屼笉鍙€嗐€?
### 5. 瀹氭湡鑷姩娓呯悊杩囨湡褰掓。
- 鏌ョ湅瑙勫垯锛歚archive_manager_get_auto_cleanup_settings`
- 淇敼瑙勫垯锛歚archive_manager_update_auto_cleanup_settings`
  - `autoCleanupEnabled`: 鏄惁鍚敤
  - `retentionDays`: 淇濈暀澶╂暟锛堥粯璁?30 澶╋級
  - `checkIntervalHours`: 妫€鏌ュ懆鏈燂紙榛樿 24 灏忔椂锛?  - `skipStarred`: 鏄惁璺宠繃鏄熸爣瀵硅瘽锛堥粯璁?true锛?  - `skipPinned`: 鏄惁璺宠繃缃《瀵硅瘽锛堥粯璁?true锛?- 绔嬪嵆鎵ц涓€娆℃竻鐞嗭細`archive_manager_run_auto_cleanup`
