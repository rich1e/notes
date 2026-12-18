## 1. 项目背景

Dayfold 是一款面向全球用户的日记应用。为了丰富日记记录体验，需要增加节日识别功能。

当用户浏览日历、创建日记或查看某一天的记录时，可以根据日期自动识别对应的节日，并展示节日名称及相关信息。

本功能需要支持：

- 中国及欧美主流国家和地区的节日。
- 固定日期节日。
- 动态日期节日。
- 宗教及文化节日。
- 国家法定节假日。
- 完全离线运行。
- 后续可扩展自定义节日。

## 2. 设计目标

### 2.1 核心目标

| 目标 | 说明 |
|---|---|
| 全球化 | 支持多个国家和地区 |
| 离线化 | 不依赖第三方 API |
| 准确性 | 支持固定日期和动态日期计算 |
| 可扩展 | 支持新增国家、节日和计算规则 |
| 轻量化 | 不引入大型第三方运行时依赖 |
| 易维护 | 节日数据与计算逻辑分离 |

### 2.2 技术选型

采用：

**Swift 节日计算引擎 + JSON 节日数据 + Foundation Calendar**

技术栈：

- Swift
- SwiftUI
- Foundation Calendar
- Codable
- JSON

不建议在 iOS App 运行时依赖 Python、Node.js 或第三方 HTTP API。

## 3. 开源项目参考

以下项目作为节日数据和计算规则的参考来源。

| 项目 | GitHub | 主要用途 |
|---|---|---|
| date-holidays | https://github.com/commenthol/date-holidays | 全球节日规则参考 |
| python-holidays | https://github.com/vacanza/holidays | 国家法定节日数据参考 |
| Nager.Date | https://github.com/nager/Nager.Date | 全球法定节假日参考 |
| Workalendar | https://github.com/workalendar/workalendar | 工作日及节日规则参考 |
| holiday-calculator | https://github.com/itsallcode/holiday-calculator | 节日规则引擎设计参考 |

注意：

以上项目的覆盖范围、规则完整度和许可证各不相同。

正式使用前需要检查各项目的 LICENSE、数据来源及商业使用限制。

建议优先借鉴 date-holidays 的规则模型，结合其他项目补充节日数据。

## 4. 系统架构

采用数据与计算逻辑分离的设计。

```text
                 Dayfold App
                      │
                      ▼
               HolidayService
                      │
                      ▼
              HolidayCalculator
                      │
          ┌───────────┴───────────┐
          │                       │
    FixedDateRule           DynamicDateRule
          │                       │
    固定日期计算             动态日期计算
          │                       │
          ├───────────┬───────────┤
          │           │           │
       Easter     NthWeekday   EasterOffset
          │           │           │
          └───────────┴───────────┘
                      │
                      ▼
                 HolidayStore
                      │
                      ▼
                Holiday JSON
                      │
                      ▼
                 Holiday Model
                      │
                      ▼
                  SwiftUI
```

核心模块：

| 模块 | 职责 |
|---|---|
| HolidayService | 对外提供节日查询服务 |
| HolidayCalculator | 计算节日具体日期 |
| HolidayRule | 定义节日计算规则 |
| HolidayStore | 加载及管理节日数据 |
| HolidayProvider | 提供指定国家的节日数据 |
| HolidayFormatter | 处理节日名称和本地化 |

## 5. 节日分类

建议将节日分为五种类型。

| 分类 | 英文 | 示例 |
|---|---|---|
| 传统节日 | Traditional | Christmas、Easter |
| 文化节日 | Cultural | Halloween、St. Patrick's Day |
| 情感节日 | Relationship | Valentine's Day、Mother's Day |
| 国家纪念日 | National | Independence Day、National Day |
| 生活节日 | Lifestyle | Earth Day、April Fool's Day |

另外，需要单独定义节日属性：

- 是否属于法定假日。
- 是否属于宗教节日。
- 是否属于公共纪念日。
- 是否属于商业或文化活动。

注意：节日分类和法定假日属性是两个独立维度。

## 6. 节日计算规则

首期支持以下四种计算方式。

### 6.1 固定日期

适用于每年日期固定的节日。

例如：

- 元旦：1月1日
- 情人节：2月14日
- 圣诞节：12月25日
- 美国独立日：7月4日

```swift
struct FixedDateRule: Codable {
    let month: Int
    let day: Int
}
```

### 6.2 每月第 N 个星期几

适用于：

- 美国母亲节：5月第二个星期日。
- 美国感恩节：11月第四个星期四。
- 美国劳动节：9月第一个星期一。

```swift
struct NthWeekdayRule: Codable {
    let month: Int
    let weekday: Int
    let occurrence: Int
}
```

weekday 建议统一使用 ISO 星期定义：

- Monday = 1
- Sunday = 7

occurrence 表示第几个星期。

### 6.3 复活节算法

复活节日期不是固定的。

西方教会通常采用格里高利历计算复活节。

复活节日期通常落在 3月22日至4月25日之间。

需要实现独立的 EasterCalculator。

```swift
protocol HolidayDateCalculator {
    func calculate(year: Int, calendar: Calendar) -> Date?
}
```

复活节算法实现后，可以衍生：

| 节日 | 计算方式 |
|---|---|
| Easter Sunday | 复活节当天 |
| Good Friday | 复活节前 2 天 |
| Easter Monday | 复活节后 1 天 |
| Ash Wednesday | 复活节前 46 天 |
| Palm Sunday | 复活节前 7 天 |

注意：不同宗教传统可能采用不同的复活节计算体系，首期优先实现西方教会算法。

### 6.4 相对日期

适用于以其他节日为基准的日期。

例如：

```swift
struct RelativeDateRule: Codable {
    let baseHolidayID: String
    let offsetDays: Int
}
```

示例：

```text
Good Friday
    基准：Easter Sunday
    偏移：-2 天

Easter Monday
    基准：Easter Sunday
    偏移：+1 天
```

## 7. 数据模型设计

### 7.1 Holiday

```swift
struct Holiday: Codable, Identifiable {
    let id: String
    let name: String
    let englishName: String
    let countryCodes: [String]
    let category: HolidayCategory
    let calculation: HolidayCalculation

    let isPublicHoliday: Bool
    let isReligious: Bool
    let description: String?
}
```

### 7.2 HolidayCategory

```swift
enum HolidayCategory: String, Codable {
    case traditional
    case cultural
    case relationship
    case national
    case lifestyle
}
```

### 7.3 HolidayCalculation

建议采用带类型标识的 Codable 数据结构，避免直接使用关联值枚举带来的 JSON 编码复杂度。

```swift
struct HolidayCalculation: Codable {
    enum RuleType: String, Codable {
        case fixed
        case nthWeekday
        case easter
        case relative
    }

    let type: RuleType

    let month: Int?
    let day: Int?

    let weekday: Int?
    let occurrence: Int?

    let offsetDays: Int?
    let baseHolidayID: String?
}
```

不同规则只需要填充对应字段。

后续如果增加农历、伊斯兰历等计算规则，可以扩展 RuleType。

### 7.4 Country

```swift
struct HolidayCountry: Codable, Identifiable {
    let id: String
    let name: String
    let englishName: String
    let regionCode: String?
}
```

国家代码采用 ISO 3166-1 Alpha-2。

例如：

- CN：中国
- US：美国
- GB：英国
- DE：德国
- FR：法国
- CA：加拿大
- AU：澳大利亚

## 8. JSON 数据组织

建议按照国家拆分 JSON 文件，避免单个文件过大。

```text
Resources/
└── Holidays/
    ├── countries.json
    ├── common.json
    ├── CN.json
    ├── US.json
    ├── GB.json
    ├── DE.json
    ├── FR.json
    ├── CA.json
    └── AU.json
```

其中：

- countries.json：国家及地区信息。
- common.json：全球通用节日。
- 国家 JSON：对应国家特有的节日。

示例：

```json
{
  "id": "valentines-day",
  "name": "情人节",
  "englishName": "Valentine's Day",
  "countryCodes": ["US", "GB", "DE", "FR", "CN"],
  "category": "relationship",
  "calculation": {
    "type": "fixed",
    "month": 2,
    "day": 14
  },
  "isPublicHoliday": false,
  "isReligious": false,
  "description": "A celebration of love and affection."
}
```

## 9. 国家与节日覆盖范围

建议分阶段实施。

### 第一阶段：核心国家

优先支持：

| 国家 | 代码 | 重点节日 |
|---|---|---|
| 中国 | CN | 春节、清明节、端午节、中秋节 |
| 美国 | US | 感恩节、独立日、劳动节 |
| 英国 | GB | 圣诞节、节礼日、复活节 |
| 加拿大 | CA | 加拿大国庆日、感恩节 |
| 澳大利亚 | AU | 澳大利亚日、圣诞节 |
| 德国 | DE | 德国统一日、复活节 |
| 法国 | FR | 巴士底日、复活节 |

### 第二阶段：扩展欧洲

- 意大利
- 西班牙
- 荷兰
- 瑞士
- 瑞典
- 挪威
- 丹麦
- 爱尔兰

### 第三阶段：全球扩展

- 日本
- 韩国
- 印度
- 巴西
- 墨西哥
- 新加坡
- 阿联酋

## 10. HolidayService API

对业务层提供统一查询接口。

```swift
protocol HolidayServiceProtocol {

    /// 获取指定日期的节日
    func holidays(
        on date: Date,
        countryCode: String
    ) -> [Holiday]

    /// 获取指定年份的节日
    func holidays(
        in year: Int,
        countryCode: String
    ) -> [HolidayOccurrence]

    /// 获取指定月份的节日
    func holidays(
        in year: Int,
        month: Int,
        countryCode: String
    ) -> [HolidayOccurrence]
}
```

其中 HolidayOccurrence 表示节日及其实际发生日期。

```swift
struct HolidayOccurrence: Identifiable {
    let id: String
    let holiday: Holiday
    let date: Date
}
```

建议在 Service 层统一处理：

1. 国家节日与全球节日合并。
2. 根据年份计算动态日期。
3. 根据日期过滤节日。
4. 同一天多个节日的合并。
5. 日期排序。
6. 年度结果缓存。

## 11. 日期与时区处理

这是全球节日日历中非常重要的部分。

建议：

- 使用 Gregorian Calendar 计算西方节日。
- 使用用户所在地区的 Calendar 和 TimeZone 处理日期展示。
- 不要通过固定的 Unix 时间戳代表节日日期。
- 使用年月日作为节日日期的逻辑标识。
- 避免跨时区转换导致日期偏移。
- 中国农历节日需要独立的农历转换能力。

对于春节、端午节、中秋节等中国传统节日，不能使用固定公历日期，需要增加 LunarCalendarCalculator。

对于斋月、开斋节等伊斯兰节日，还需要考虑历法和地区差异。

## 12. 性能与缓存

节日数量较少，不需要复杂的数据库。

建议：

- JSON 在应用启动时按需加载。
- 每年计算一次节日数据。
- 按国家和年份缓存计算结果。
- 日历月份切换时直接读取缓存。
- 不需要每次展示日历都重新计算。

缓存 Key：

```text
holiday_{countryCode}_{year}
```

例如：

```text
holiday_US_2026
holiday_CN_2026
holiday_GB_2026
```

## 13. UI 展示建议

节日信息可以应用在三个地方。

### 13.1 日历页面

在对应日期下方展示节日标识。

例如：

```text
      December 2026

  Mon  Tue  Wed  Thu  Fri

   21   22   23   24   25
                         🎄
                       Christmas
```

建议：

- 普通节日使用轻量标签。
- 重要节日可以使用图标。
- 同一天多个节日只展示一个主要标识，其他内容通过详情展开。

### 13.2 日记编辑页面

用户创建日记时，如果当天存在节日，可以自动展示节日信息。

例如：

```text
December 25, 2026

🎄 Christmas Day

今天有什么特别的事情？
```

节日信息不应该强制写入日记正文。

### 13.3 节日详情

点击节日后展示：

- 节日名称。
- 英文名称。
- 节日介绍。
- 所属国家。
- 节日分类。
- 是否为法定假日。

## 14. 测试方案

需要重点测试以下场景：

| 测试项目 | 测试内容 |
|---|---|
| 固定日期 | 元旦、圣诞节、情人节 |
| 动态日期 | 母亲节、感恩节 |
| 复活节 | 不同年份的日期计算 |
| 相对日期 | Good Friday、Easter Monday |
| 跨年 | 12月31日、1月1日 |
| 闰年 | 2月29日及相关日期处理 |
| 时区 | 美国、欧洲、中国 |
| 多国家 | 同一天多个国家节日 |
| 缓存 | 重复查询结果一致 |
| 离线 | 无网络情况下正常使用 |

建议增加 2025—2035 年的节日计算基准测试数据。

## 15. 开发阶段规划

### Phase 1：基础能力

- 建立 Holiday 数据模型。
- 实现 HolidayCalculator。
- 实现固定日期规则。
- 实现每月第 N 个星期几规则。
- 实现西方复活节算法。
- 实现相对日期规则。
- 实现 HolidayService。

### Phase 2：节日数据

- 建立全球通用节日数据。
- 建立中国节日数据。
- 建立美国节日数据。
- 建立英国、德国、法国、加拿大、澳大利亚节日数据。
- 完成节日数据校验。

### Phase 3：UI 集成

- 日历节日标识。
- 日记编辑页节日提示。
- 节日详情展示。
- 根据用户地区过滤节日。

### Phase 4：扩展能力

- 农历节日计算。
- 伊斯兰历节日。
- 更多国家和地区。
- 自定义节日。
- 节日数据版本更新。

## 16. 验收标准

1. 不依赖网络即可查询节日。
2. 支持首期规划的国家和地区。
3. 固定日期节日计算准确。
4. 动态日期节日计算准确。
5. 复活节及其衍生节日计算准确。
6. 同一天允许存在多个节日。
7. 支持不同国家的节日展示。
8. 不同地区时区切换不会造成日期偏移。
9. 节日数据与计算逻辑相互独立。
10. 新增节日不需要修改核心计算引擎。

## 17. 最终技术决策

| 项目 | 决策 |
|---|---|
| 开发语言 | Swift |
| UI 框架 | SwiftUI |
| 日期处理 | Foundation Calendar |
| 数据格式 | JSON |
| 数据模型 | Codable |
| 节日计算 | 本地规则引擎 |
| 数据来源 | date-holidays、python-holidays 等开源项目 |
| 网络依赖 | 无 |
| 数据库 | 首期不需要 |
| 缓存 | 内存缓存 |
| 首期国家 | CN、US、GB、DE、FR、CA、AU |

**核心原则：节日数据与计算引擎分离，国家与节日分类分离，日期计算与 UI 展示分离。**

这样 Dayfold 可以在保持轻量化的同时，逐步构建自己的全球节日体系。