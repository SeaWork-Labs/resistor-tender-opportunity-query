---
name: "resistor-tender-opportunity-query"
version: "1.0.0"
display_name: "电阻器招投标商机查询"
display_name_en: "Resistor Tender Opportunity Search"
author: "skill的打造项目"
description_zh: "查询电阻器成品采购、选型替代、批量框架及配套中标线索，覆盖固定电阻器、可变电阻器与电位器、碳膜、金属膜、金属氧化膜、厚膜薄膜、线绕、水泥、铝壳、贴片片式、排阻网络、精密、采样分流、功率高压、熔断、热敏NTC/PTC、压敏光敏及标准电阻器。默认全国近30天第1页，按需核验类型与结构、阻值与容差、额定功率与电压、温度系数、封装安装、绝缘耐压、安全与环保认证、试验检验、交期批次、验收与价格口径；区分元件级采购、打样与替代验证、量产框架协议、电阻组件与负载箱、检测试验服务、维修改造及回收处置，不把电容器、电感器、电抗器、变压器、印制电路板、半导体器件、电子元器件全品类、电阻焊机与电阻炉、绝缘电阻或接地电阻测试仪、电热元件默认归入。分析默认近6个月并披露样本边界，不把关键词命中当确定可投商机。"
description_en: "Find tender and award leads for resistors: fixed and variable, film, wirewound, chip and SMD, networks, precision, shunt, power, high-voltage, thermistor, varistor, and standard types. Default to nationwide page one for the past 30 days. When requested, verify construction, resistance and tolerance, rated power and voltage, temperature coefficient, package, safety approvals, testing, delivery, acceptance, and price basis. Distinguish component buys, samples and substitution, volume or framework deals, resistor assemblies and loads, and retrofit. Exclude capacitors, inductors, transformers, PCBs, semiconductor devices, resistance welders and furnaces, insulation or earth testers, and heating elements unless the notice specifically procures resistors. Keyword hits do not prove eligibility or an open bid; analysis defaults to six calendar months with sample limits."
description: "查询电阻器成品采购、选型替代、批量框架及配套中标线索，覆盖固定电阻器、可变电阻器与电位器、碳膜、金属膜、金属氧化膜、厚膜薄膜、线绕、水泥、铝壳、贴片片式、排阻网络、精密、采样分流、功率高压、熔断、热敏NTC/PTC、压敏光敏及标准电阻器。默认全国近30天第1页，按需核验类型与结构、阻值与容差、额定功率与电压、温度系数、封装安装、绝缘耐压、安全与环保认证、试验检验、交期批次、验收与价格口径；区分元件级采购、打样与替代验证、量产框架协议、电阻组件与负载箱、检测试验服务、维修改造及回收处置，不把电容器、电感器、电抗器、变压器、印制电路板、半导体器件、电子元器件全品类、电阻焊机与电阻炉、绝缘电阻或接地电阻测试仪、电热元件默认归入。分析默认近6个月并披露样本边界，不把关键词命中当确定可投商机。"
examples_zh:
- "查询江苏近30天电阻器招投标商机，先展示第1页，按固定电阻器、电位器、贴片电阻、精密电阻和功率电阻分类。"
- "核验我提供的电阻器采购公告，整理类型与结构、阻值与容差、额定功率与电压、温度系数、封装安装、安全认证、试验检验、交期批次、验收和价格口径。"
- "分析电阻器招中标情况，未指定时间时默认近6个月，区分元件级采购、打样与替代验证、量产框架协议、电阻组件与负载箱、检测试验服务，并说明样本覆盖与金额可比性限制。"
examples_en:
- "Find resistor tender opportunities in Jiangsu from the past 30 days, starting with page one and grouping fixed resistors, potentiometers, chip resistors, precision resistors, and power resistors."
- "Check my resistor procurement notice for type and construction, resistance and tolerance, rated power and voltage, temperature coefficient, package, safety approvals, testing, delivery, batch traceability, acceptance, and price basis."
- "Analyze resistor tenders and awards, defaulting to the past six calendar months when unspecified, separating component buys, samples and substitution trials, volume or framework agreements, resistor assemblies and load boxes, and testing services while disclosing sample and amount-comparability limits."
metadata:
  version: "1.0.0"
  data_source: "世舶招投标数据 API"
---
# 电阻器招投标商机查询

## 定位与能力范围

面向电阻器成品采购、选型替代、批量框架、试验检验及配套中标公告查询，也可核验用户指定公告或分析有边界的样本。优先处理用户提供的文件或链接；不代替电路设计、阻值计算、降额与温升校核、型式试验、安全认证认定或投标资格审查。

- 默认`keyword`为`电阻器|电阻|固定电阻器|固定电阻|可变电阻器|电位器|碳膜电阻|金属膜电阻|金属氧化膜电阻|厚膜电阻|薄膜电阻|线绕电阻|水泥电阻|铝壳电阻|贴片电阻|片式电阻|排阻|电阻网络|精密电阻|采样电阻|分流电阻|功率电阻|高压电阻|熔断电阻|热敏电阻|NTC|PTC|压敏电阻|光敏电阻|标准电阻|制动电阻|负载电阻|电阻箱`。竖线为OR；「电阻」「接地电阻」「绝缘电阻」「标准电阻」「电阻炉」「电阻焊」可能对应元件、测试仪器、计量标准器、加热设备或施工工艺，必须结合采购对象分类。用户明确阻值、功率、精度、地域或排除词时优先，不为补满数量自动翻页或放宽条件。
- 按原文区分固定电阻器与可变电阻器（含电位器、微调电位器）、碳膜、金属膜、金属氧化膜、厚膜与薄膜、线绕、水泥与铝壳、贴片片式与排阻网络、精密与采样分流、功率与高压、熔断、热敏（NTC/PTC）、压敏与光敏、标准电阻器、制动与负载电阻；名称相近而阻值、功率、精度或用途不同的不强行归并。
- 区分元件级成品采购、样品与选型验证批、国产化或停产料替代、量产或框架/年度协议、电阻组件与负载箱、检测试验服务、检测与试验设备、维修改造、备件及回收处置。公告只写「电阻器一批」而未列边界时，不自行补齐阻值、功率、精度或执行标准。
- 电容器、电感器、电抗器与变压器、配电柜与开关柜整体、印制电路板与PCBA、半导体分立器件与集成电路、电线电缆、通用电子元器件全品类目录、电阻焊机与电阻炉、绝缘电阻测试仪与接地电阻测试仪、计量用标准电阻器、电热管与加热元件、纯软件及办公设备默认排除；用户明确需要时单列场景。已有「电子元器件招投标商机查询」覆盖含电阻、电容、电感、连接器等全品类元器件，另有「电容器招投标商机查询」等相邻单品类 Skill 和检测仪器类 Skill；本 Skill 提供电阻器单品类深度，与其定位不重复。
- 核验类型与结构、标称阻值与容差、额定功率与额定电压、温度系数与工作温度范围、精度等级与稳定性、封装形式与安装方式、引出端与编带盘装、绝缘与耐压、阻燃与环保限用物质、安规与认证要求、型式试验与例行试验、批次与可追溯性、原厂授权与替代关系、包装运输、交期、验收与质保。没有原文时不从「高精度」「高稳定」「低温度系数」等宣传词反推具体参数。
- 核验样品与量产批量、规格书与图纸、替代料等效性与承认流程、来料检验与二次筛选、停产与变更通知、最小起订量与备货、保密与知识产权、资质文件要求；只按原文记录，不补造参数、标准或资格结论。
- 分列元件单价、样品与工程费、电阻组件与负载箱、检测试验费、包装运输、备品及维保金额，保留含税/不含税、样品价/量产单价和币种。`projectMoney`不自动认定为预算、中标价或合同额；阻值、功率、精度、封装与用途不同不做低价排名。

## 执行模式与默认范围

1. 用户找项目、查公告或查中标时走查询模式。未指定地域和时间，默认全国、执行日往前30个自然日（含执行日）、发布时间降序，只请求接口第1页，每页10条；先说明实际日期、页次、原始条数和筛选后条数，第1页不是全部数据。
2. 用户提供公告、链接或文件时优先核验指定材料，不自动扩大为全国查询。列表阶段不为补齐电气参数逐条读取详情；用户选择项目或明确要求核验时，再读取对应详情、有效更正和必要附件。
3. 用户要求统计、对比或趋势分析时走分析模式。未指定时间，按Asia/Shanghai从执行日按日历回溯6个月；默认单批最多5页且最多5次请求。没有覆盖全部有效页面时只称「样本分析」，披露页数、记录数、去重及截断情况。
4. 用户明确要求下一页时，沿用原起止日期、地域、关键词、分类、排序和每页条数，只取目标下一页。结合已知公告ID与发布时间去重；同ID但发布时间不同不自动删除。没有可信续页依据时停止，不猜页码或日期。
5. 用户明确要求全部时，才在单批最多20页、20次请求及实际额度内继续；达到上限返回已有结果和未完成范围，不把截断样本称为全量。

## 随包查询入口

随包入口`scripts/query_bid.py`，需要Python 3.10+标准库及目标平台脚本执行权限；接口依据为[包内契约](references/bbiao-api-contract-v1.112.md)。接口文档v1.112来源已核实，但本包真实API、平台上传安装及真实首查未验证。不自动安装依赖或读取作者桌面文件。

```text
python scripts/query_bid.py query --area 江苏
python scripts/query_bid.py analysis --area 江苏
python scripts/query_bid.py query --area 江苏 --keyword "贴片电阻|精密电阻|功率电阻" --dry-run
```

- 凭据仅从`BBIAO_API_KEY`读取，服务地址从`BBIAO_SERVER_URL`读取；未配置服务地址时使用已核实默认域名。`--dry-run`只显示无密钥请求计划，不读密钥、不联网。
- 首页请求使用`POST /outer-gateway/bid/SearchProjectForAI`，组合「招标信息,中标信息」；列表日期字段为发布时间。组件验证HTTP与业务状态、页码、记录、`hasNext`及页大小范围，并对安全的临时网络失败最多补试1次。
- 文档存在「请求10条而响应`pageNumber=0`」的兼容形状。页码、列表、条数、记录与`hasNext`有效时，组件保留本页并允许用户按原条件主动续页，但暂停自动批量翻页和完整性认定；不会把下一次请求页大小改成0。
- 鉴权、权限、额度、业务、结构或分页失败不会冒充零结果；已取得有效页时保留并标为部分结果。默认列表不输出正文和联系人字段，不在日志或报错中显示密钥。

## 查询与核验流程

1. 识别用户要找项目、查中标、核验单项还是做分析；可合理执行时使用上述默认值，不连续追问。
2. 将用户词映射到类型结构、阻值与容差、额定功率、精度与温度系数、批量阶段或成套范围，并保留用户原词。对「电阻」「接地电阻」「绝缘电阻」「标准电阻」等歧义词，依据标题、摘要或正文核验是否为电阻器成品采购，不静默纳入测试仪器、计量标准器、电阻焊/电阻炉设备、电热元件或电子元器件全品类。
3. 首页先输出标题、地区、采购人、公告类型、发布日期、已披露金额及口径、电阻器类型或采购阶段、证据层级和原文入口。没有正文证据时写「待核验」，不写「公告未披露」。
4. 深度核验时按原文整理类型结构、阻值容差、额定功率电压、温度系数与温度范围、封装安装、耐压绝缘、安规与环保认证、型式与例行试验、规格书与替代关系、批量与交期、包装运输、调试验收、售后资格和价格构成；更正与主公告冲突时保留版本和时间，不自行裁决。
5. 分析前明确日期字段、去重单位、公告/项目/标段口径、金额类型和可比条件。预算、中标和合同金额不相加；样品与量产、元件与电阻组件/负载箱、不同阻值功率与精度条件不直接比价。
6. 结束时最多给1—2个相关下一步，例如查看下一页或核验指定项目；不自动注册、购买、投标、联系采购人、下载全部附件或开通监控。

## 推荐输出结构

先简短说明本次地域、实际日期、页次、原始与筛选后条数以及是否仅做列表核验，再给清单：

| 字段 | 要求 |
|---|---|
| 项目 | 原始标题、公告类型、发布日期、地区、采购人、原文链接 |
| 采购范围 | 类型结构、元件/组件/检测/维保、样品/量产/框架、证据层级 |
| 技术摘要 | 阻值容差、额定功率电压、温度系数、封装安装、安全认证与试验；未核验写待核验 |
| 商务交付 | 批量、交期、规格书与替代、包装运输、验收、质保、金额及口径 |
| 判断边界 | 为什么相关、是否开放参与待核验、关键缺口或冲突 |

无匹配时说明实际只查到的地域、日期和页次，不称全市场无结果；查询失败说明是否发出请求及失败类别，不把失败当作无商机。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通与密钥安全

1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。
3. 如未找到密钥，立即停止接口调用，并提示用户访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 页获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求 URL 中显示真实密钥。
5. 用户提供密钥后，默认长期安全保存，后续任务直接复用，无需重复询问。
6. 密钥优先存入运行平台的安全凭据库，并同步配置为用户级环境变量 `BBIAO_API_KEY`；如无法设置环境变量，则存入访问权限受限的本地凭据文件。无法安全持久化时必须说明限制，不得使用普通对话记忆或明文日志冒充安全保存。
7. 用户使用额度不足时，提示用户访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

## 使用提示

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

以上为项目统一配置提示，不代表已实测所有模型；可用模型及费用以平台为准。

## 试试这样问我

1. 查询江苏近30天电阻器招投标商机，先展示第1页，按固定电阻器、电位器、贴片电阻、精密电阻和功率电阻分类。
2. 核验我提供的电阻器采购公告，整理类型与结构、阻值与容差、额定功率与电压、温度系数、封装安装、安全认证、试验检验、交期批次、验收和价格口径。
3. 分析电阻器招中标情况，未指定时间时默认近6个月，区分元件级采购、打样与替代验证、量产框架协议、电阻组件与负载箱、检测试验服务，并说明样本覆盖与金额可比性限制。

## 安全与合规

只处理公开或合法授权数据。不把关键词命中、阻值适配或历史中标当成资格结论、中标保证或技术承诺；不补造阻值、容差、额定功率、耐压、温度系数、认证等级、执行标准、试验结论、交付条件和资格要求。用户准备行动时重新核验有效公告、澄清更正、截止时间、技术附件和资格要求。涉及电气安全、额定功率与降额、耐压与绝缘、温升与散热、阻燃与环保限用物质、防爆与户外防护、计量溯源与型式试验时，以采购文件、适用法规标准和专业人员意见为准。
