

```python
import pandas as pd
df = pd.read_excel('/Users/chengjun/github/cjc/cases/1.xlsx')
df = df.dropna(subset = [u'正文']) # drop 3 lines of nan
df1 = df[u'正文']
df1 = [i.encode('utf8') for i in df1]  
df.head()
```




<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>公众号昵称</th>
      <th>微信号</th>
      <th>公众号类别</th>
      <th>作者</th>
      <th>发布位置</th>
      <th>是否原创</th>
      <th>标题</th>
      <th>文章链接</th>
      <th>摘要</th>
      <th>正文</th>
      <th>阅读数</th>
      <th>点赞数</th>
      <th>图片链接</th>
      <th>原文链接</th>
      <th>视频链接</th>
      <th>音乐链接</th>
      <th>音频链接</th>
      <th>发布时间</th>
      <th>更新时间</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>中国政府网</td>
      <td>zhengfu</td>
      <td>政务</td>
      <td>NaN</td>
      <td>0</td>
      <td>0</td>
      <td>李克强“盯”住农民工欠薪：决不能让他们背井离乡流汗再流泪</td>
      <td>http://mp.weixin.qq.com/s?__biz=MzA4MDA0MzcwMA...</td>
      <td>“农民工在外打工非常不易，决不能让他们背井离乡流汗再流泪！”李克强斩钉截铁地说。</td>
      <td>丨来源：新京报新媒体鲁甸地震受灾群众甘永荣的一句话，让李克强总理的表情立刻凝重起来。“你打工...</td>
      <td>99787</td>
      <td>4554</td>
      <td>http://mmbiz.qpic.cn/mmbiz_jpg/k5d4lfEvkEx48SG...</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>2017-01-24 11:31:02</td>
      <td>2017-01-27 11:32:16</td>
    </tr>
    <tr>
      <th>1</th>
      <td>中国政府网</td>
      <td>zhengfu</td>
      <td>政务</td>
      <td>NaN</td>
      <td>0</td>
      <td>0</td>
      <td>总理对话农民工，问过哪些问题？</td>
      <td>http://mp.weixin.qq.com/s?__biz=MzA4MDA0MzcwMA...</td>
      <td>总理考察活动时和农民工聊过什么话题？说过哪些话？中国政府网为你一一梳理。</td>
      <td>总理考察活动时和农民工聊过什么话题？说过哪些话？中国政府网为你一一梳理。 总理和农民工聊过这...</td>
      <td>74762</td>
      <td>1222</td>
      <td>http://mmbiz.qpic.cn/mmbiz_jpg/k5d4lfEvkEyCDU3...</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>2017-01-30 13:32:28</td>
      <td>2017-02-02 11:32:48</td>
    </tr>
    <tr>
      <th>2</th>
      <td>中国政府网</td>
      <td>zhengfu</td>
      <td>政务</td>
      <td>NaN</td>
      <td>0</td>
      <td>0</td>
      <td>云南考察 | 李克强：农民工欠薪问题必须反复抓、抓到底</td>
      <td>http://mp.weixin.qq.com/s?__biz=MzA4MDA0MzcwMA...</td>
      <td>李克强23日考察灾后重建的云南鲁甸，再三问询围拢人群，有没有没领到工资的农民工？现场陆续有人...</td>
      <td>李克强春节前重回鲁甸李克强23日重回云南鲁甸考察灾后重建。看到这里焕然一新的面貌，总理说，你...</td>
      <td>69503</td>
      <td>2377</td>
      <td>http://mmbiz.qpic.cn/mmbiz_jpg/k5d4lfEvkEy53Yn...</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>2017-01-23 23:23:37</td>
      <td>2017-01-26 13:16:40</td>
    </tr>
    <tr>
      <th>3</th>
      <td>中国政府网</td>
      <td>zhengfu</td>
      <td>政务</td>
      <td>NaN</td>
      <td>0</td>
      <td>0</td>
      <td>李克强：决不能让农民工的辛勤付出得不到回报</td>
      <td>http://mp.weixin.qq.com/s?__biz=MzA4MDA0MzcwMA...</td>
      <td>李克强：决不能让农民工的辛勤付出得不到回报</td>
      <td>2月3日，春节后的首个工作日，国务院召开常务会议，其中议题之一便是部署建立解决农民工工资拖欠...</td>
      <td>67701</td>
      <td>1210</td>
      <td>http://mmbiz.qpic.cn/mmbiz_png/k5d4lfEvkEzLbUj...</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>2017-02-04 07:58:42</td>
      <td>2017-02-07 11:38:30</td>
    </tr>
    <tr>
      <th>4</th>
      <td>中国政府网</td>
      <td>zhengfu</td>
      <td>政务</td>
      <td>NaN</td>
      <td>0</td>
      <td>0</td>
      <td>48小时!总理帮震区农民工“讨”回欠薪</td>
      <td>http://mp.weixin.qq.com/s?__biz=MzA4MDA0MzcwMA...</td>
      <td>48小时！总理帮震区农民工“讨”回欠薪</td>
      <td>丨来源：新京报新媒体1月25日早上8点半，甘永荣的银行卡里打进来5.8万元。这是李克强总理帮...</td>
      <td>66964</td>
      <td>2429</td>
      <td>http://mmbiz.qpic.cn/mmbiz_jpg/k5d4lfEvkEzCa5w...</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>2017-01-26 16:18:39</td>
      <td>2017-01-29 11:57:45</td>
    </tr>
  </tbody>
</table>
</div>




```python
len(df1)
```




    1228



# Topic Modeling


```python
def jieba_tokenizer(doc):
    import jieba
    tokens = jieba.cut(doc)
    tokens = [el for el in tokens if len(el) > 1]
    str1 = open("/Users/chengjun/github/cjc/data/stopwords.txt", 'r').read()
    str1 = str1.split()
    str1 = [i.decode('utf8') for i in str1] # add this line
    tokens = [el for el in tokens if el not in str1]
    return tokens
```


```python
text_train_seg = []                 
for k, doc in enumerate(df1):
    if k % 100 == 0:
        print k
    text_train_seg.append(jieba_tokenizer(doc) )
```

    0
    100
    200
    300
    400
    500
    600
    700
    800
    900
    1000
    1100
    1200



```python
len(text_train_seg)
```




    1228




```python
print ' '.join(text_train_seg[1])
```

    总理 考察 活动 农民工 聊过 话题 中国政府 网为 梳理 总理 农民工 聊过 农民工 欠薪 发现 解决 农民工 家庭 顶梁柱 国家 脊梁 人文 关怀 人性 照顾 身暖心 李克强 云南 2017 23 去年 收入 决不能 农民工 背井离乡 流汗 流泪 23 下午 李克强 重返 云南 昭通 鲁甸 龙头 山镇 甘家 安置 考察 灾后 恢复 重建 情况 走进 甘永荣 家中 去年 收入 李克强 两年 重庆 水电 维修 万块 拿到 甘永荣 回答 总理 家中 顶梁柱 伤害 伤害 全家 违背 市场 规则 违背 道德 良心 决不能 农民工 背井离乡 流汗 流泪 云南 2017 23 农民工 欠薪 发现 解决 这一 反复 李克强 23 考察 灾后 重建 云南 鲁甸 再三 问询 围拢 人群 有没有 领到 工资 农民工 现场 陆续 有人 举手 抹泪 总理 随即 命令 随行 国务院 部门 负责同志 农民工 欠薪 发现 解决 这一 反复 治标 治本 这是 政府 必尽 责任 海南 2016 25 家庭 顶梁柱 国家 脊梁 项目 造福 更多人 健康 踏着 泥泞 土地 李克强 25 来到 海南 博鳌 乐城 国际 医疗 旅游 先行 建设 工地 农民工 生活状况 得知 一位 工人 每月 9000 8000 回老家 总理 省吃俭用 增加 家庭收入 项目 造福 更多人 健康 家庭 顶梁柱 国家 脊梁 吉林 2015 收入 有没有 上五险 一金 生活 条件 农村 李克强 来到 长春市 灯泡 电线 有限公司 这家 国企 改制 股份公司 现有 7500 多名 工人 周边 农村 总理 特别 关心 农民工 融入 城市 询问 收入 有没有 上五险 一金 生活 条件 农村 鼓励 多学 技术 技术 更高 收入 更好 吉林 2015 外出 打工 确保 领到 工资 李克强 长春市 南部 新城 综合 交通枢纽 工程 考察 得知 施工 企业 重庆 一家 劳务 公司 合作 农民工 办理 工资卡 每月 发工资 总理 用工 企业 劳动力 富余 地方 劳务 公司 合作 办法 农民工 不远万里 外出 打工 确保 领到 工资 贵州 2015 14 这是 家乡 味道 召唤 回家 西部 进城 务工人员 就近 就业 李克强 撕开 纸盖 开水 一碗 老坛 酸菜 香气 四溢 14 贵州 黎洛 高速 农民工 服务站 总理 面端 返乡 农民工 吴奇 李克强 在场 农民工 这是 家乡 味道 召唤 回家 国家 加快 推进 新型 城镇化 进度 西部 进城 务工人员 就近 就业 贵州 2015 14 进城 务工人员 返乡 提供 服务 人文 关怀 人性 照顾 贵州 黎洛 高速 中潮 服务区 农民工 服务站 返乡 农民工 免费 提供 茶水 泡面 法律咨询 用工 信息 服务 李克强 14 专程到 看望 歇脚 农民工 总理 服务站 代表 政府 进城 务工人员 返乡 提供 服务 人文 关怀 人性 照顾 身暖心 内蒙古 2014 22 城市 建设 功臣 这方面 技术 学好 将来 多活 22 赤峰 污水处理 项目 工地 李克强 走上 脚手架 农民工 交谈 城市 地上 工程 贡献 力量 地下工程 长久 发展 打基础 城市 建设 功臣 城市 地下 设施 历史 欠账 未来 地下工程 这方面 技术 学好 将来 多活 重庆 2014 27 干活 身体 保护 中国 发展 棒棒 精神 2014 27 下午 重庆 万州 考察 李克强 总理 来到 港口 码头 群众 亲切 交流 60 棒棒 何绍强 李克强 接过 手中 扁担 磨得 润滑 这行 年头 关切 地抚 老何 腰背 叮嘱 干活 身体 保护 李克强 棒棒 深情 地说 了不起 一分钱 流汗 挣来 中国 勤劳 象征 中国 发展 潜力 韧性 勤劳 推动 中国 发展 负重 前行 爬坡 越坎 担当 不负 重托 棒棒 精神 陕西 2014 27 春节 回来 平安 回家 27 李克强 安康 旬阳 金坡村 看望 留守 儿童 12 杨康 家里 李克强 询问 屋子 上学 不远 拨通 父亲 电话 春节 回来 家里 放心 平安 回家 听到 父亲 声音 小姑娘 李克强 安慰 爸爸 赶回来 团圆饭 信息 值得 关注 点击 图片 查看 纪录片 2016 总理 瞬间 新春快乐



```python

```
