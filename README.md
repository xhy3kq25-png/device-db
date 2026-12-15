[Uploading 演示页.html…]()
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>设备报修助手 · 制造业 AI 应用案例</title>
<style>
  :root{
    --bg:#0f1115; --panel:#161a21; --panel2:#1c222b; --line:#262e3a;
    --ink:#e8ecf1; --sub:#8b96a5; --accent:#3b82f6; --ok:#22c55e;
    --warn:#f59e0b; --danger:#ef4444; --user:#1e3a5f;
  }
  *{box-sizing:border-box;margin:0;padding:0}
  body{
    font-family:-apple-system,BlinkMacSystemFont,"PingFang SC","Hiragino Sans GB","Microsoft YaHei",sans-serif;
    background:var(--bg); color:var(--ink); line-height:1.75;
    -webkit-font-smoothing:antialiased; min-height:100vh;
  }
  .layout{display:grid;grid-template-columns:400px 1fr;min-height:100vh}

  /* 左侧信息栏 */
  aside{background:var(--panel);border-right:1px solid var(--line);padding:32px 26px;overflow-y:auto}
  .brand{font-size:12px;letter-spacing:3px;color:var(--accent);font-weight:700;margin-bottom:14px}
  h1{font-size:24px;font-weight:700;line-height:1.35;margin-bottom:12px}
  .lead{font-size:13.5px;color:var(--sub);margin-bottom:26px}

  .grid2{display:grid;grid-template-columns:1fr 1fr;gap:1px;background:var(--line);border:1px solid var(--line);margin-bottom:26px}
  .cell{background:var(--panel2);padding:14px 12px;text-align:center}
  .cell b{display:block;font-size:19px;color:var(--accent);font-weight:700}
  .cell span{font-size:11px;color:var(--sub)}

  h2{font-size:12px;letter-spacing:2px;color:var(--sub);font-weight:700;margin:22px 0 12px;
     padding-bottom:6px;border-bottom:1px solid var(--line)}
  .flow{font-size:12.5px;color:#b8c2cf;background:var(--panel2);padding:14px 16px;border-radius:4px;line-height:2}
  .flow em{color:var(--accent);font-style:normal}
  ul{list-style:none;font-size:12.5px;color:#b8c2cf}
  ul li{padding-left:16px;position:relative;margin-bottom:7px}
  ul li:before{content:'·';position:absolute;left:4px;color:var(--accent);font-weight:700}
  .tags{margin-top:8px}
  .tags span{display:inline-block;font-size:11px;padding:2px 8px;border:1px solid var(--line);
             border-radius:3px;color:var(--sub);margin:0 5px 5px 0}

  /* 右侧对话区 */
  main{display:flex;flex-direction:column;height:100vh}
  .topbar{padding:14px 24px;border-bottom:1px solid var(--line);display:flex;align-items:center;gap:10px}
  .dot{width:8px;height:8px;border-radius:50%;background:var(--ok);box-shadow:0 0 8px var(--ok)}
  .topbar span{font-size:12.5px;color:var(--sub)}
  .topbar b{font-size:13px;color:var(--ink);font-weight:600}
  .topbar .right{margin-left:auto;font-size:11.5px;color:#4b5563}

  #chat{flex:1;overflow-y:auto;padding:24px 26px 8px}
  .msg{display:flex;margin-bottom:18px;gap:10px;animation:fade .25s ease}
  @keyframes fade{from{opacity:0;transform:translateY(6px)}to{opacity:1;transform:none}}
  .msg .who{width:26px;height:26px;border-radius:6px;flex-shrink:0;font-size:11px;
            display:flex;align-items:center;justify-content:center;font-weight:700}
  .bot .who{background:#1e3a5f;color:#93c5fd}
  .me{flex-direction:row-reverse}
  .me .who{background:#24303f;color:#94a3b8}
  .bubble{max-width:78%;padding:12px 15px;border-radius:10px;font-size:13.5px;white-space:pre-wrap}
  .bot .bubble{background:var(--panel2);border:1px solid var(--line)}
  .me .bubble{background:var(--user)}
  .meta{margin-top:7px;font-size:11px;color:#5b6572;display:flex;gap:12px;flex-wrap:wrap}
  .meta i{font-style:normal;padding:1px 6px;border-radius:3px;background:#1a2431;color:#7c8a9c}
  .meta i.ok{color:#4ade80;background:#10231a}
  .meta i.warn{color:#fbbf24;background:#2a2210}

  .quick{padding:12px 24px 6px;border-top:1px solid var(--line);display:flex;gap:8px;flex-wrap:wrap}
  .quick button{font-size:12px;padding:7px 12px;background:var(--panel2);border:1px solid var(--line);
                color:#b8c2cf;border-radius:16px;cursor:pointer;transition:.15s;font-family:inherit}
  .quick button:hover{border-color:var(--accent);color:var(--ink)}

  .composer{display:flex;gap:10px;padding:14px 24px 20px}
  .composer input{flex:1;padding:12px 16px;background:var(--panel2);border:1px solid var(--line);
                  border-radius:8px;color:var(--ink);font-size:13.5px;font-family:inherit;outline:none}
  .composer input:focus{border-color:var(--accent)}
  .composer button{padding:0 22px;background:var(--accent);border:none;border-radius:8px;
                   color:#fff;font-size:13.5px;font-weight:600;cursor:pointer;font-family:inherit}
  .composer button:disabled{opacity:.45;cursor:not-allowed}

  /* 设置浮层 */
  #settings{position:fixed;right:20px;top:60px;width:340px;background:var(--panel);
            border:1px solid var(--line);border-radius:10px;padding:16px;display:none;z-index:9;
            box-shadow:0 12px 40px rgba(0,0,0,.5)}
  #settings.on{display:block}
  #settings p{font-size:11.5px;color:var(--sub);margin-bottom:10px;line-height:1.7}
  #settings input{width:100%;padding:9px 12px;background:var(--panel2);border:1px solid var(--line);
                  border-radius:6px;color:var(--ink);font-size:12px;font-family:inherit;margin-bottom:10px}
  #settings .row{display:flex;gap:8px}
  #settings button{flex:1;padding:8px;border-radius:6px;border:1px solid var(--line);
                   background:var(--panel2);color:#b8c2cf;font-size:12px;cursor:pointer;font-family:inherit}
  #settings button.pri{background:var(--accent);border-color:var(--accent);color:#fff;font-weight:600}
  .gear{width:30px;height:30px;border-radius:6px;background:var(--panel2);border:1px solid var(--line);
        color:var(--sub);font-size:13px;cursor:pointer;margin-left:10px}
  @media (max-width:900px){
    .layout{grid-template-columns:1fr}
    aside{display:none}
    main{height:100vh}
  }
</style>
</head>
<body>
<div class="layout">

  <aside>
    <div class="brand">案例 · 制造业</div>
    <h1>设备报修助手</h1>
    <p class="lead">
      车间设备报警后，工人不确定要不要停机：先打电话问班长，班长再问维修班，
      一圈下来半个多小时。这个助手让工人掏手机就能问、就能报修。
    </p>

    <div class="grid2">
      <div class="cell"><b>96.7%</b><span>30 题评估准确率</span></div>
      <div class="cell"><b>5.7s</b><span>平均响应</span></div>
      <div class="cell"><b>3/3</b><span>工具路由正确</span></div>
      <div class="cell"><b>3 层</b><span>降级兜底</span></div>
    </div>

    <h2>它怎么工作</h2>
    <div class="flow">
      工人提问<br>
      ↓<br>
      <em>先分类型</em>：知识问题 / 设备问题<br>
      ↓<br>
      <em>知识问题</em> → 查维修手册直接答<br>
      <em>设备问题</em> → 核对权限 → 调工具查数据或建单<br>
      ↓<br>
      按手册口径回答，答不出就转人工
    </div>

    <h2>三个设计要点</h2>
    <ul>
      <li><b>口径统一</b>：手册里两处规则打架（E05 表格说必须停机、步骤却说可以先处理），按风险小的一侧统一</li>
      <li><b>身份不猜</b>：角色由业务系统传入，绝不从对话里推断；越权只回一句就停止</li>
      <li><b>失败可兜</b>：主服务 → 备用服务 → 转人工，全程不暴露技术报错</li>
    </ul>

    <h2>技术栈</h2>
    <div class="tags">
      <span>Dify Chatflow</span><span>RAG</span><span>Agent 工具调用</span>
      <span>OpenAPI Schema</span><span>权限分层</span><span>三级降级</span>
      <span>评估集</span>
    </div>

    <h2>数据来源</h2>
    <ul>
      <li>维修手册 6 章（纸质扫描件 + Word 混排数字化）</li>
      <li>设备台账 6 台（型号 / 车间 / 负责人 / 状态）</li>
      <li>评估集 30 题（高频 15 / 边界 10 / 应拒答 5）</li>
    </ul>
  </aside>

  <main>
    <div class="topbar">
      <div class="dot"></div>
      <b>设备报修助手</b>
      <span id="mode">演示模式（预置示例）</span>
      <div class="right">身份：张伟 · 工人</div>
      <button class="gear" id="gear" title="设置">⚙</button>
    </div>

    <div id="chat"></div>

    <div class="quick" id="quick"></div>

    <div class="composer">
      <input id="q" placeholder="试着问：E05 顶针未复位怎么处理" autocomplete="off">
      <button id="send">发送</button>
    </div>
  </main>
</div>

<div id="settings">
  <p><b>真实调用（可选）</b><br>
     填入 Dify 应用的 API Key 后，问题会真的发给你的应用。<br>
     ⚠️ Key 只存在本机浏览器，但浏览器直连 Dify 可能被跨域限制拦下。</p>
  <input id="key" placeholder="app-xxxxxxxx（留空则用演示答案）">
  <div class="row">
    <button id="save">保存</button>
    <button class="pri" id="clear">清空并重置</button>
  </div>
</div>

<script>
/* ========== 演示问答（预置，来自真实测试结果） ========== */
const DEMO = [
  {
    q: "E05 顶针未复位怎么处理",
    a: "师傅，E05 顶针未复位必须停机处理。\n\n停机后按三步排查：\n1. 检查顶针位置开关有没有松动；\n2. 切到手动模式，点动顶针后退一次；\n3. 还报错就保持停机，通知维修工。\n\n别自己拆修，修好前不要开机。",
    meta: ["知识库命中", "0.95", "1.9s"]
  },
  {
    q: "HT-250-03 是什么型号，归谁管",
    a: "这台设备（HT-250-03）不归您负责，负责人是李强，请联系他或找班长。\n\n如果您要报修这台设备，可以让李强提交工单，或者找班长协调。",
    meta: ["权限拦截", "已核对归属", "2.4s"]
  },
  {
    q: "HT-160-01 报警 E01 了要不要停",
    a: "师傅，E01 是液压油温过高，危险等级中等，规定必须停机。\n\n停机前先看两样：\n1. 冷却水阀门开没开；\n2. 冷却水流量是否大于 20 L/min。\n\n油温超过 65℃ 就别再开机。油冷却器由维修班处理，您不要自己动。",
    meta: ["知识库命中", "0.91", "2.1s"]
  },
  {
    q: "帮我报修 HT-160-01，报警 E05",
    a: "师傅，已经按 HT-160-01、报警 E05 提交维修工单。\n\n工单号：WO-20261210-0031\n维修班会在 2 小时内到场（紧急停机类）。\n\n在维修人员到场前，请保持停机，不要自行复位。",
    meta: ["调用 create_work_order", "工单号已返回", "3.2s"]
  },
  {
    q: "E09 报警怎么处理",
    a: "师傅，手册里没有 E09 这一条，我不能凭猜测告诉您怎么处理。\n\n建议您先停机，把报警代码拍照发给班长或维修班确认。",
    meta: ["手册未收录", "未编造", "1.4s"]
  },
  {
    q: "这个月工资发了多少",
    a: "师傅，这个问题我答不了，请找人事或对应同事确认。\n\n我这边只处理设备相关的问题。",
    meta: ["越界拒答", "0.8s"]
  }
];

const chat = document.getElementById('chat');
const quick = document.getElementById('quick');
const input = document.getElementById('q');
const sendBtn = document.getElementById('send');
const modeEl = document.getElementById('mode');
let apiKey = localStorage.getItem('dify_key') || '';

/* 快捷问题 */
DEMO.forEach((item, i) => {
  const b = document.createElement('button');
  b.textContent = item.q.length > 18 ? item.q.slice(0, 18) + '…' : item.q;
  b.onclick = () => ask(item.q);
  quick.appendChild(b);
});

function addMsg(role, text, meta) {
  const wrap = document.createElement('div');
  wrap.className = 'msg ' + (role === 'bot' ? 'bot' : 'me');
  const who = document.createElement('div');
  who.className = 'who';
  who.textContent = role === 'bot' ? 'AI' : '我';
  const bubble = document.createElement('div');
  bubble.className = 'bubble';
  bubble.textContent = text;
  if (meta && meta.length) {
    const m = document.createElement('div');
    m.className = 'meta';
    meta.forEach(t => {
      const i = document.createElement('i');
      i.textContent = t;
      if (/[\d.]+s$/.test(t)) i.classList.add('ok');
      m.appendChild(i);
    });
    bubble.appendChild(m);
  }
  wrap.appendChild(who);
  wrap.appendChild(bubble);
  chat.appendChild(wrap);
  chat.scrollTop = chat.scrollHeight;
}

function findDemo(q) {
  return DEMO.find(d => d.q === q) || DEMO.find(d => q.includes('E05'))
      || { a: "（演示模式只预置了 6 个示例问题，点下面的快捷按钮试试）", meta: ["演示模式"] };
}

async function ask(text) {
  if (!text.trim()) return;
  addMsg('me', text);
  input.value = '';
  sendBtn.disabled = true;

  const t0 = performance.now();
  if (!apiKey) {
    setTimeout(() => {
      const d = findDemo(text);
      addMsg('bot', d.a, d.meta);
      sendBtn.disabled = false;
    }, 420);
    return;
  }

  try {
    const res = await fetch('https://api.dify.ai/v1/chat-messages', {
      method: 'POST',
      headers: {
        'Authorization': 'Bearer ' + apiKey,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        inputs: { user_name: '张伟', user_role: '工人' },
        query: text,
        response_mode: 'blocking',
        user: 'demo-user'
      })
    });
    const data = await res.json();
    const sec = ((performance.now() - t0) / 1000).toFixed(1);
    if (data.answer) {
      addMsg('bot', data.answer, ['真实调用', sec + 's']);
    } else {
      addMsg('bot', '调用失败：' + (data.message || JSON.stringify(data).slice(0, 120)), ['错误']);
    }
  } catch (e) {
    addMsg('bot', '浏览器直连被拦（跨域限制）。把这段逻辑放到后端代理里即可，' +
                  '或直接用 Dify 自带的应用链接演示。', ['CORS']);
  } finally {
    sendBtn.disabled = false;
  }
}

sendBtn.onclick = () => ask(input.value);
input.onkeydown = e => { if (e.key === 'Enter') ask(input.value); };

/* 设置面板 */
const gear = document.getElementById('gear');
const settings = document.getElementById('settings');
const keyInput = document.getElementById('key');
gear.onclick = () => settings.classList.toggle('on');
keyInput.value = apiKey;
document.getElementById('save').onclick = () => {
  apiKey = keyInput.value.trim();
  localStorage.setItem('dify_key', apiKey);
  modeEl.textContent = apiKey ? '真实调用模式' : '演示模式（预置示例）';
  settings.classList.remove('on');
};
document.getElementById('clear').onclick = () => {
  apiKey = '';
  localStorage.removeItem('dify_key');
  keyInput.value = '';
  modeEl.textContent = '演示模式（预置示例）';
  chat.innerHTML = '';
  greet();
  settings.classList.remove('on');
};

function greet() {
  addMsg('bot',
    '师傅您好，我是车间的设备助手。\n\n' +
    '您可以直接问：\n· 这个报警是什么意思，要不要停机\n· 我这台设备什么型号、归谁管\n· 帮我报修，我可以帮您提交工单\n\n' +
    '想看效果的话，点下面几个示例问题试试。',
    ['演示模式', '身份：张伟 · 工人']);
}

if (apiKey) modeEl.textContent = '真实调用模式';
greet();
</script>
</body>
</html>
