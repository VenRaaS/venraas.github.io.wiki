為了接受 momo 大量的推薦請求，rec api 需盡可能地將產生推薦會使用到的資料(推薦模型、商品資訊、使用者瀏覽歷程等)儲存在 rac api 的 cache(記憶體) 中，提高 rec api 效率，
但資料量很大(ES的資料有1.6E筆)，無法完全儲存在 rec api 的記憶體中，因此只能將部分較常用的資料儲存在記億體。

降低 cache 資料儲存量會讓 rec api 的回應時間變慢(因為需較頻繁地去後端資料庫ES查詢資料)，
雖然儲存越多資料在 cache 越能加快 rec api 的回應時間，但記憶體使用量太大，會讓 rec api 不穩定，可能會有狀況發生，例如 garbage collection 時間太長，影響 rec api 回應時間。

透過不斷地壓測，找到一個 cache 資料儲存量，既能符合客戶回應時間的要求(一秒打1000個請求，90%都能在2秒內回應)，又能不要存太多資料在記憶體，造成 rec api 不穩定。

使用 java 的 jstat 工具觀察 rec api (tomcat) 的記憶體使用狀況，觀察 rec api 是否使用過多的記憶體，也觀察 garbage collection 的情形(做一次GC要花多少時間、做完GC是否有正常地將記憶體釋放出來)

附圖 AFTER_GC.JPG 是在 itri 壓測的數據，圖中黃色的地方，在 GC 前 rec api 使用了 19.39G 的記憶體，GC 後變成只使用 2.13G，有正常地在釋放記憶體。

![](https://trello-attachments.s3.amazonaws.com/59ae2ab4b959ca1e8b836029/599661fc806f6d16d2bee5d2/c7a7a229da7e544548b7c2a44fd14971/AFTER_GC.JPG)

先前版本沒有設定 cache 資料量上限，會造成存太多資料到 rec api 記憶體，導致 rec api 不穩定。
目前的版本，降低 rec api cache 資料量，能維持差不多回應時間，cache 資料量如下：

{
"_cache_company": "1",
"_cache_rec_logic": "7",
"_cache_category": "10000",
"_cache_goods": "200000",
"_cache_tp_goods": "200000",
"_cache_group2category": "1",
"_cache_group_feat_rank": "1",
"_cache_group_sort": "1",
"_cache_online_pref_last_k_online_prefs": "10000",
"_cache_online_pref_top_100_count_table": "10000",
"_cache_online_user_align_last_uid": "10000",
"_cache_online_user_align_last_guids": "10000",
"_cache_breadcrumb": "0",
"_cache_c2i_model": "10000",
"_cache_category_flatten": "0",
"_cache_goods_category_flatten": "200000",
"_cache_i2i_model": "200000",
"_cache_vig": "200000"
}

momo 端 rec api 記憶體狀況(2017/09/26)，參考附圖 20170926_234_GC.PNG

![](https://trello-attachments.s3.amazonaws.com/59ae2ab4b959ca1e8b836029/599661fc806f6d16d2bee5d2/ef974b48c368e180c47f9fc58d7d3670/20170926_234_GC.PNG)

做完第 381 次 GC，tomcat 取得的記憶體用量為 2.26G，實際使用的記憶體用量為 2.01G
做完第 382 次 GC，tomcat 取得的記憶體用量為 2.26G，實際使用的記憶體用量為 1.38G

在作第 382 次 GC 前，使用了 2.01G 的記憶體，做過 GC 後，降到只剩 1.38G 的記憶體用量，有正常地在做 GC 釋放記憶體