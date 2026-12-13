<script setup lang="ts">
import portraitUrl from '../assets/photos/avatar.webp'
import wangzheUrl from '../assets/photos/wangzhe.webp'
import catSilverUrl from '../assets/photos/cat_silver.webp'
import travelUrl from '../assets/photos/travel_new.webp'
import practice1Url from '../assets/photos/practice_1.webp'
import practice2Url from '../assets/photos/practice_2.webp'
import practice3Url from '../assets/photos/practice_3.webp'
import xhsUrl from '../assets/photos/xhs_profile.webp'
import xhsPost1Url from '../assets/photos/xhs_post_1.webp'
import xhsPost2Url from '../assets/photos/xhs_post_2.webp'
import meowlogHomeUrl from '../assets/projects/meowlog-home.webp'
import meowlogJournalUrl from '../assets/projects/meowlog-journal.webp'
import mealplannerWeeklyUrl from '../assets/projects/mealplanner-weekly.webp'
import { useReveal } from '../composables/useReveal'

useReveal()

const base = import.meta.env.BASE_URL

interface Metric {
  value: string
  label: string
}

interface Experience {
  time: string
  role: string
  company: string
  desc: string
  metrics: Metric[]
}

interface Project {
  title: string
  org: string
  context: string
  actions: string[]
  result: string
  repo?: string
}

interface SkillCategory {
  cat: string
  items: string[]
}

interface PlaygroundLink {
  label: string
  href: string
}

interface PlaygroundImage {
  src: string
  alt: string
}

interface Playground {
  title: string
  desc: string
  tag: string
  links: PlaygroundLink[]
  images?: PlaygroundImage[]
  flow?: string[]
  featured?: boolean
}

const experiences: Experience[] = [
  {
    time: '2026.07 - 2026.12',
    role: 'AI 治理产品经理',
    company: '小红书 · 专业号智能治理',
    desc: '负责专业号入驻 Agent 的产品规划及推进，并参与资质造假专项治理，覆盖用户漏斗分析、知识库建设、材料预检与风控策略。',
    metrics: [
      { value: '+25%', label: '入驻 Agent 实验组一次性通过率同比提升' },
      { value: '13.37% → 1.93%', label: '新入驻专业号资质造假浓度' },
    ],
  },
  {
    time: '2026.04 - 2026.06',
    role: '大模型产品经理',
    company: '杉数科技 · B 端智慧教育',
    desc: '参与智慧教育产品 Colorclaw 规划，负责多 Agent 协作架构、人机协同实训流程及 AI 能力评价看板设计。',
    metrics: [
      { value: '3 所', label: '合作高校' },
      { value: '千万级', label: '预计交付额' },
    ],
  },
  {
    time: '2025.11 - 2026.03',
    role: 'AI 语音产品经理',
    company: '科大讯飞 · 智慧出行',
    desc: '聚焦车载多媒体 Agent，清洗归因数十万条历史语音日志，推动 12 项高优先级功能与“本地规则 + 云端 LLM”混合架构落地。',
    metrics: [
      { value: '< 35%', label: '音乐类负反馈率' },
      { value: '90% / 85%', label: '标准 / 模糊指令执行成功率' },
    ],
  },
  {
    time: '2025.06 - 2025.09',
    role: 'AI 产品经理',
    company: '阿里巴巴 · 夸克 App',
    desc: '从 0 到 1 参与 AI 简历工具设计，基于 STAR 法则优化 Prompt，并通过 Bad Case 归因、Few-shot 与 A/B 测试提升生成质量。',
    metrics: [
      { value: '+15%', label: 'AI 生成内容用户采纳率提升' },
      { value: '< 3 秒', label: '单份简历平均生成耗时' },
    ],
  },
]

const projects: Project[] = [
  {
    title: '专业号入驻智能 Agent 建设',
    org: '小红书 · AI 治理产品经理 · 2026.07 - 2026.12',
    context: '驳回订单中客户修改时长占总时长 91.5%，约 75% 的驳回源于不符合平台规则。商家在行业选择、材料准备和资质填写环节缺少及时、具体的指导。',
    actions: [
      '拆解入驻漏斗及审核数据，定位行业选择、材料准备、资质信息填写等关键问题。',
      '设计覆盖入驻前、中、后的 Agent：提供准入咨询、行业推荐、信息回填、字段指导、材料预检、审核状态查询、驳回解读、修改指引及申诉入口。',
      '建设 TOP 驳回标签解读知识库，规范 Reason Code、触发原因、修改指引与正反示例，整理行业身份映射、资质清单和结构化规则。',
    ],
    result: '首期灰度 15% 流量，实验组一次性通过率同比提升 25%，审核时长平均下降 4 小时。',
  },
  {
    title: '专业号资质造假智能化治理',
    org: '小红书 · AI 治理产品经理 · 2026.07 - 2026.12',
    context: '针对模板造假、单图造假与对公绕过等问题，建立风险感知、策略治理与团伙识别相协同的治理链路。',
    actions: [
      '与算法、数分、运营协作设计风险标签、评估流程和指标体系，搭建风险监测看板，识别金融、房地产等高危行业约 50% 的潜在风险账号。',
      '参与相似模板拦截、假公章识别及 RPA 资质验真等机审能力建设。',
      '梳理团伙账号关联特征与分级建图规则，支持团伙风险的实时识别与程度判断。',
    ],
    result: '各类策略日均拦截 2,000+ 违规账号，新入驻专业号资质造假浓度由 13.37% 降至 1.93%。',
    repo: 'https://github.com/Sinera-kiki/pro-qual-fraud-eval',
  },
  {
    title: '多媒体 Agent 混合架构设计',
    org: '科大讯飞 · AI 语音产品经理 · 2025.11 - 2026.03',
    context: '数十万条历史语音日志显示，音乐类异常中 48% 源于功能缺失、33% 源于语义理解偏差，单纯依赖大模型无法解决确定性功能缺口。',
    actions: [
      '提出“功能补全优先于 AI 优化”的 MVP 路径，推动第三方播放器支持、定时播放等 12 项高优先级功能落地。',
      '协助设计“本地规则为主、云端 LLM 为辅”的混合路由架构：明确指令本地匹配，复杂指令由大模型完成语义推理与槽位提取。',
      '以结构化 JSON 对接车机执行，在响应速度、确定性与泛化能力之间取得平衡。',
    ],
    result: '音乐类负反馈率降至 35% 以下，标准指令执行成功率提升至 90%，模糊指令提升至 85%。',
  },
  {
    title: '简历优化 Agent 设计',
    org: '阿里巴巴 · 夸克 App · 2025.06 - 2025.09',
    context: '用户原始简历输入普遍存在口语化、无重点的问题，大模型直接改写又容易产生空洞表达与幻觉。',
    actions: [
      '完成竞品分析与移动端交互设计，从 0 到 1 参与简历管理闭环、模板库、一键导入和模块管理等功能设计。',
      '基于 STAR 法则设计“动作词 + 量化结果”的结构化 Prompt，将口语化经历转化为专业、业务导向的表达。',
      '建立生成质量评估与 A/B 测试机制，针对 Bad Case 引入 Few-shot 策略，提升输出稳定性与可用性。',
    ],
    result: '单份简历平均生成耗时缩减至 3 秒内，整体 AI 优化内容用户采纳率突破 60%。',
  },
]

const secondaryProjects: Project[] = [
  {
    title: 'Colorclaw AI 实训平台',
    org: '杉数科技 · 大模型产品经理 · 2026.04 - 2026.06 · 次要项目',
    context: '面向高校教学场景，将 AI 能力封装为可编排的教学节点，让学生围绕真实业务任务完成多 Agent 协作实训。',
    actions: [
      '设计单 / 多 Agent 模式，支持系统 Prompt、多角色与私有数据集绑定。',
      '设计“阅读任务简报—组建 Agent 团队—完成实训任务”的项目制工作流。',
      '参与 Skill 资产管理、权限与额度看板设计，并搭建 AI 过程评价看板。',
    ],
    result: '平台完成二期开发并上线，与 3 所高校达成合作，预计交付额千万元。',
  },
]

const skills: SkillCategory[] = [
  {
    cat: 'AI 工程 · AI Craft',
    items: ['Cursor / Claude Code 编程', 'Coze / Dify Agent 编排', 'Prompt 工程与 Few-shot', 'Bad Case 归因与评估'],
  },
  {
    cat: '产品设计 · Product',
    items: ['PRD / 竞品分析 / 排期', 'Axure RP · Figma 原型', '需求拆解与 MVP 规划', '用户访谈与画像'],
  },
  {
    cat: '数据能力 · Data',
    items: ['SQL 多表联查 · 窗口函数', 'Python · Pandas · NumPy · R', 'A/B 实验设计', '描述性统计分析'],
  },
  {
    cat: '工程基础 · Engineering',
    items: ['C / C++ / Python', 'Git · Docker · GitHub Actions', 'React · FastAPI · PWA', 'Linux 部署与 CI/CD'],
  },
]

const playgrounds: Playground[] = [
  {
    title: 'MeowLog · AI 伴侣猫',
    desc: '独立完成产品设计、玩法数值与前后端研发。通过长效记忆、离线状态推演、探险手帐和轻量换装，让 AI 陪伴从一次性对话变成持续的养成关系。',
    tag: '主打独立产品 · 情感陪伴 · 游戏化养成 · 全栈研发',
    images: [
      { src: meowlogHomeUrl, alt: 'MeowLog 猫咪小屋真实产品界面' },
      { src: meowlogJournalUrl, alt: 'MeowLog 探险手帐真实产品界面' },
    ],
    links: [
      { label: '在线体验 ↗', href: 'http://154.8.153.135:8000' },
      { label: '产品复盘 ↗', href: 'https://github.com/Sinera-kiki/meowlog-ai-companion/blob/main/docs/PRODUCT_CASE_STUDY.md' },
      { label: 'GitHub 源码 ↗', href: 'https://github.com/Sinera-kiki/meowlog-ai-companion' },
    ],
    featured: true,
  },
  {
    title: '一周好好吃 · MealPlanner AI',
    desc: '面向独居青年的周餐规划助手，将餐次、预算、忌口和库存转化为动态餐单与采购清单。大模型负责搭配创意，规则引擎负责忌口、安全与业务硬约束。',
    tag: 'AI + 规则引擎 · 完整使用闭环 · PWA',
    images: [
      { src: mealplannerWeeklyUrl, alt: 'MealPlanner 动态周餐单真实产品界面' },
    ],
    links: [
      { label: '交互演示 ↗', href: 'https://sinera-kiki.github.io/wanting-meal-planner/' },
      { label: 'GitHub 源码 ↗', href: 'https://github.com/Sinera-kiki/wanting-meal-planner' },
    ],
  },
  {
    title: 'AI 早报自动推送工具',
    desc: '每日聚合 AI 实验室、科技媒体与 arXiv 资讯，经 DeepSeek 去重、筛选和结构化摘要后生成 HTML 邮件，并通过 GitHub Actions 自动调度。',
    tag: '轻量自动化工具 · 信息聚合 · 技术验证',
    flow: ['多源 RSS', 'DeepSeek 摘要', 'HTML 邮件'],
    links: [
      { label: '查看 GitHub 源码 ↗', href: 'https://github.com/Sinera-kiki/ai-daily-digest' },
    ],
  },
]
</script>

<template>
  <div id="top"></div>

  <!-- ============ Hero ============ -->
  <section class="hero">
    <div class="wrap">
      <div class="hero-grid">
        <div class="hero-text">
          <div class="hero-eyebrow">Portfolio · 2027 Graduate</div>
          <h1 class="hero-title">邓婉婷<br /><em>Wanting Deng</em></h1>
          <p class="hero-slogan">懂技术的边界，<br />也对业务结果负责。</p>
          <div class="hero-meta">
            <div class="hero-meta-row"><span>求职方向</span><strong>AI 产品经理 / 大模型应用</strong></div>
            <div class="hero-meta-row"><span>教育背景</span><strong>东南大学（985）· 2027 届</strong></div>
            <div class="hero-meta-row"><span>实习经历</span><strong>小红书 / 阿里巴巴 / 科大讯飞 / 杉数科技</strong></div>
            <div class="hero-meta-row"><span>期望城市</span><strong>北京 / 上海 / 杭州</strong></div>
          </div>
          <div class="hero-cta">
            <a href="#projects" class="btn btn-primary">查看核心项目 →</a>
            <a :href="base + 'wanting-deng-resume.pdf'" target="_blank" rel="noopener" class="btn btn-ghost">下载最新简历 PDF</a>
          </div>
        </div>
        <div class="hero-portrait-wrap">
          <div class="hero-portrait">
            <img fetchpriority="high" :src="portraitUrl" alt="邓婉婷个人照片" class="portrait-illust" />
            <div class="portrait-caption">- Wanting Deng -</div>
          </div>
        </div>
      </div>
      <a href="#experience" class="scroll-hint" aria-label="向下查看实习经历">
        <span>Scroll</span>
        <span class="scroll-hint-arrow">↓</span>
      </a>
    </div>
  </section>

  <!-- ============ Experience ============ -->
  <section id="experience" class="section-alt">
    <div class="wrap" data-reveal>
      <div class="section-label">— Experience</div>
      <h2 class="section-title">实习经历</h2>
      <p class="section-intro">围绕 AI 产品、Agent 与数据策略，把模糊问题拆成可验证、可上线的方案。</p>
      <div class="timeline">
        <article v-for="item in experiences" :key="item.company" class="tl-item">
          <div class="tl-time">{{ item.time }}</div>
          <div class="tl-main">
            <h3 class="tl-role">{{ item.role }}</h3>
            <div class="tl-company">{{ item.company }}</div>
            <p class="tl-desc">{{ item.desc }}</p>
          </div>
          <div class="tl-metrics">
            <div v-for="metric in item.metrics" :key="metric.label" class="tl-metric">
              <div class="tl-metric-value">{{ metric.value }}</div>
              <div class="tl-metric-label">{{ metric.label }}</div>
            </div>
          </div>
        </article>
      </div>
    </div>
  </section>

  <!-- ============ Projects ============ -->
  <section id="projects">
    <div class="wrap">
      <div class="section-label" data-reveal>— Selected Projects</div>
      <h2 class="section-title" data-reveal>核心项目</h2>
      <p class="section-intro" data-reveal>先看问题与结果，再按需展开关键行动。</p>
      <div class="projects-grid">
        <article v-for="(project, index) in projects" :key="project.title" class="project-card" data-reveal>
          <div class="project-num">Project {{ String(index + 1).padStart(2, '0') }}</div>
          <h3 class="project-title">{{ project.title }}</h3>
          <div class="project-org">{{ project.org }}</div>
          <p class="project-context">{{ project.context }}</p>
          <div class="project-result">
            <span class="project-outcome-label">Outcome · 项目结果</span>
            <strong>{{ project.result }}</strong>
          </div>
          <details class="project-details">
            <summary>查看关键行动</summary>
            <ul>
              <li v-for="action in project.actions" :key="action">{{ action }}</li>
            </ul>
          </details>
          <a v-if="project.repo" :href="project.repo" target="_blank" rel="noopener" class="project-source">查看 GitHub 源码 ↗</a>
        </article>
      </div>

      <div class="secondary-projects" data-reveal>
        <article v-for="project in secondaryProjects" :key="project.title" class="secondary-project">
          <div>
            <div class="project-num">More Experience</div>
            <h3 class="project-title">{{ project.title }}</h3>
            <div class="project-org">{{ project.org }}</div>
            <p class="project-context">{{ project.context }}</p>
          </div>
          <div class="secondary-outcome">{{ project.result }}</div>
          <details class="project-details secondary-details">
            <summary>查看关键行动</summary>
            <ul>
              <li v-for="action in project.actions" :key="action">{{ action }}</li>
            </ul>
          </details>
        </article>
      </div>
    </div>
  </section>

  <!-- ============ Independent AI Projects ============ -->
  <section id="playground" class="section-alt">
    <div class="wrap" data-reveal>
      <div class="section-label">— Independent AI Projects</div>
      <h2 class="section-title">独立产品与工具</h2>
      <p class="section-intro">用真实可运行的产品验证想法，而不只停留在概念与原型。</p>
      <div class="playground-grid">
        <article v-for="play in playgrounds" :key="play.title" class="play-card" :class="{ 'play-card-featured': play.featured }">
          <div v-if="play.images" class="play-media" :class="{ 'play-media-single': play.images.length === 1 }">
            <a v-for="image in play.images" :key="image.src" :href="image.src" target="_blank" rel="noopener" class="play-image-link">
              <img loading="lazy" :src="image.src" :alt="image.alt" />
            </a>
          </div>
          <div v-else-if="play.flow" class="automation-flow" aria-label="AI 早报工作流程">
            <template v-for="(step, index) in play.flow" :key="step">
              <span class="flow-step">{{ step }}</span>
              <span v-if="index < play.flow.length - 1" class="flow-arrow">→</span>
            </template>
            <span class="flow-caption">GitHub Actions · 每日自动运行</span>
          </div>
          <div class="play-content">
            <div class="play-tag">{{ play.tag }}</div>
            <h3 class="card-title">{{ play.title }}</h3>
            <p class="play-desc">{{ play.desc }}</p>
            <div class="play-card-links">
              <a v-for="link in play.links" :key="link.href" :href="link.href" target="_blank" rel="noopener" class="play-card-link">{{ link.label }}</a>
            </div>
          </div>
        </article>
      </div>
    </div>
  </section>

  <!-- ============ Skills ============ -->
  <section id="skills">
    <div class="wrap" data-reveal>
      <div class="section-label">— Skills &amp; Honors</div>
      <h2 class="section-title">工具箱</h2>
      <div class="skills-grid">
        <div v-for="skill in skills" :key="skill.cat" class="skill-box">
          <h3 class="skill-cat">{{ skill.cat }}</h3>
          <ul class="skill-list">
            <li v-for="item in skill.items" :key="item">{{ item }}</li>
          </ul>
        </div>
      </div>
      <div class="honors">
        <div class="honor-item"><div class="honor-value">全国银奖</div><div class="honor-label">中国国际大学生创新大赛</div></div>
        <div class="honor-item"><div class="honor-value">国家奖学金</div><div class="honor-label">National Scholarship</div></div>
        <div class="honor-item"><div class="honor-value">CET-6</div><div class="honor-label">College English Test Band 6</div></div>
        <div class="honor-item"><div class="honor-value">985</div><div class="honor-label">东南大学 · 信息管理与信息系统</div></div>
      </div>
    </div>
  </section>

  <!-- ============ Creator & Practice ============ -->
  <section id="creator" class="section-alt">
    <div class="wrap" data-reveal>
      <div class="section-label">— Content &amp; Practice</div>
      <h2 class="section-title">内容创作与社会实践</h2>
      <p class="section-intro">从个人账号、校园媒体到社会调研，持续练习选题、表达与传播。</p>

      <div class="creator-grid">
        <article class="creator-card">
          <div class="creator-stats" aria-label="小红书内容运营数据">
            <div><strong>6.9 万</strong><span>累计赞藏</span></div>
            <div><strong>1.8 万</strong><span>单篇点赞</span></div>
            <div><strong>9,220</strong><span>单篇收藏</span></div>
          </div>
          <div class="xhs-gallery" aria-label="小红书运营数据截图">
            <a :href="xhsUrl" target="_blank" rel="noopener"><img loading="lazy" :src="xhsUrl" alt="小红书主页数据" /></a>
            <a :href="xhsPost1Url" target="_blank" rel="noopener"><img loading="lazy" :src="xhsPost1Url" alt="高中数学合集数据" /></a>
            <a :href="xhsPost2Url" target="_blank" rel="noopener"><img loading="lazy" :src="xhsPost2Url" alt="校园内容数据" /></a>
          </div>
          <h3 class="card-title">个人账号运营</h3>
          <p class="creator-desc">围绕学习方法与校园生活持续创作，账号现有 1199 名粉丝。高中数学合集共 11 篇，校园竞选类内容最高浏览量超过 6 万。</p>
          <a href="https://xhslink.cn/o/2QX17q6dgMZ" target="_blank" rel="noopener" class="play-card-link creator-link">查看小红书主页 ↗</a>
        </article>

        <article class="creator-card">
          <div class="creator-media article-list">
            <a href="https://mp.weixin.qq.com/s/FwAIb7jRoS6hx0N7FWFu2g" target="_blank" rel="noopener" class="wx-article-link">十二连｜追光而遇，沐光而行 ↗</a>
            <a href="https://mp.weixin.qq.com/s/vOwuXKbrMJZG5FZSTaCKwQ" target="_blank" rel="noopener" class="wx-article-link">有人丨专访朱道元教授 ↗</a>
            <a href="https://mp.weixin.qq.com/s/eF_ZVoP6_3TSGdKwZDO-tA" target="_blank" rel="noopener" class="wx-article-link">十二连｜拨云见日，寻觅“消失的 TA” ↗</a>
            <div class="article-more">等 50+ 篇推文与深度报道</div>
          </div>
          <h3 class="card-title">校园内容策划</h3>
          <p class="creator-desc">曾任校团委宣传部主任，负责选题、采访、撰稿与排版，覆盖军训专题、人物采访与研究生数模赛事，相关内容累计浏览 1 万+。</p>
        </article>

        <article class="creator-card practice-card">
          <div class="practice-copy">
            <div class="play-tag">怀珠韫玉实践团 · 队长</div>
            <h3 class="card-title">延安社会实践</h3>
            <p class="creator-desc">统筹选题、路线、分工与传播，围绕非遗剪纸与老兵口述史完成一手资料采集和跨媒介内容呈现。</p>
            <div class="practice-metrics">
              <div><strong>国家专项</strong><span>社会实践优秀奖</span></div>
              <div><strong>校十佳</strong><span>优秀实践团队</span></div>
              <div><strong>10000+</strong><span>内容浏览量</span></div>
            </div>
            <details class="practice-more">
              <summary>查看实践内容与报道</summary>
              <div class="practice-summary">
                <div><strong>非遗传播</strong><span>访谈剪纸技艺传承人，将一手材料转化为图文与短视频，在抖音、小红书、B 站等平台传播。</span></div>
                <div><strong>老兵口述史</strong><span>访谈八一敬老院革命老战士，完成口述资料采集、整理与内容呈现。</span></div>
              </div>
              <div class="practice-links">
                <a href="https://mp.weixin.qq.com/s/rjVFeU6EHNO184h584MZ8Q" target="_blank" rel="noopener" class="wx-article-link">剪影千年 · 探访非遗剪纸传承人 ↗</a>
                <a href="https://mp.weixin.qq.com/s/joGEP1Bl9TpBYoPSYWaNAw" target="_blank" rel="noopener" class="wx-article-link">铭记历史 · 探访八一敬老院老兵 ↗</a>
                <a href="https://mp.weixin.qq.com/s/vXw89KnwAXLlAmYPonXSFg" target="_blank" rel="noopener" class="wx-article-link">延安情韵 · 文创设计一览 ↗</a>
                <a href="https://mp.weixin.qq.com/s/Uw_S8CQB_NWINhcBdnMhqA" target="_blank" rel="noopener" class="wx-article-link">集中实践总结 · 怀珠韫玉实践团 ↗</a>
              </div>
            </details>
          </div>
          <div class="practice-gallery">
            <img loading="lazy" :src="practice1Url" alt="探访八一敬老院革命老战士" />
            <img loading="lazy" :src="practice3Url" alt="探访非遗剪纸传承人" />
            <img loading="lazy" :src="practice2Url" alt="街头党史宣传实践" />
          </div>
        </article>
      </div>
    </div>
  </section>

  <!-- ============ About ============ -->
  <section id="about">
    <div class="wrap" data-reveal>
      <div class="section-label">— About Me</div>
      <h2 class="section-title">工作之外，也在理解人</h2>
      <div class="about-panel">
        <div class="about-copy">
          <p>我习惯先找到问题真正卡住的地方，再选择解决方案。无论做产品、写内容还是辅导学生，我都更关注具体的人如何理解、选择和行动。</p>
          <p>喜欢阅读、民谣、旅行和猫狗，也长期玩王者辅助。这些兴趣让我保留对情绪、协作与真实场景的敏感。</p>
          <div class="about-tags">
            <span class="about-tag">阅读与民谣</span>
            <span class="about-tag">旅行观察</span>
            <span class="about-tag">猫狗爱好者</span>
            <span class="about-tag">王者辅助 · 巅峰 2000 分</span>
          </div>
        </div>
        <div class="about-snapshot">
          <div class="snapshot-stats">
            <div><strong>10 名</strong><span>长期辅导学生</span></div>
            <div><strong>50+ 篇</strong><span>校园推文与报道</span></div>
          </div>
          <div class="about-photos">
            <img loading="lazy" :src="catSilverUrl" alt="长毛银渐层猫咪" />
            <img loading="lazy" :src="travelUrl" alt="旅行中的海边游船" />
            <img loading="lazy" :src="wangzheUrl" alt="王者荣耀辅助战绩" />
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ============ Contact ============ -->
  <section id="contact" class="contact">
    <div class="wrap" data-reveal>
      <div class="section-label">— Get in Touch</div>
      <h2 class="contact-title">如果你也在找一个 <em>能把 AI 做“落地”</em> 的人</h2>
      <p class="contact-sub">欢迎聊聊 · 大模型应用 / AI Agent 产品经理岗位<br />期望城市：北京 · 上海 · 杭州</p>
      <div class="contact-items">
        <div class="contact-item contact-email"><div class="label">Email</div><div class="value"><a href="mailto:dwt15229556298@163.com">dwt15229556298@163.com</a></div></div>
        <div class="contact-item"><div class="label">WeChat</div><div class="value">15229556298</div></div>
        <div class="contact-item"><div class="label">Phone</div><div class="value"><a href="tel:+8615229556298">+86 152 2955 6298</a></div></div>
        <div class="contact-item"><div class="label">GitHub</div><div class="value"><a href="https://github.com/Sinera-kiki" target="_blank" rel="noopener">Sinera-kiki</a></div></div>
        <div class="contact-item"><div class="label">Resume PDF</div><div class="value"><a :href="base + 'wanting-deng-resume.pdf'" target="_blank" rel="noopener">下载 ↓</a></div></div>
      </div>
    </div>
  </section>
</template>
