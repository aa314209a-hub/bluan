<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>勇者鬥惡龍怪物仙境</title>
<style>
  * { box-sizing: border-box; user-select: none; margin: 0; padding: 0; font-family: "Microsoft JhengHei", "PingFang TC", sans-serif; }
  body { background: #141c17; color: #f1f5f9; overflow: hidden; height: 100vh; width: 100vw; }
  canvas { display: block; width: 100%; height: 100%; cursor: crosshair; }

  .hud-top-left {
    position: fixed; top: 12px; left: 12px; width: 355px;
    background: rgba(15, 22, 28, 0.93); border: 1px solid #334155;
    border-radius: 8px; padding: 10px 12px; box-shadow: 0 4px 14px rgba(0,0,0,0.55); z-index: 10;
  }
  .row-between { display: flex; justify-content: space-between; align-items: center; }
  .badge-lv { background: #eab308; color: #0f172a; font-weight: bold; font-size: 12px; padding: 1px 6px; border-radius: 4px; }
  .sub-line { font-size: 12px; color: #cbd5e1; margin-top: 4px; }
  .dqm-stats-grid {
    display: grid; grid-template-columns: repeat(4, 1fr); gap: 4px;
    background: #0b1116; border: 1px solid #1e293b; border-radius: 5px;
    padding: 4px 6px; margin-top: 5px; font-size: 11px; text-align: center;
  }
  .dqm-stats-grid span { color: #94a3b8; display: block; font-size: 10px; }
  .dqm-stats-grid strong { color: #f8fafc; font-size: 12px; }

  .skill-tags { display: flex; gap: 4px; margin-top: 6px; flex-wrap: wrap; }
  .skill-tag { background: #1e293b; border: 1px solid #475569; font-size: 10.5px; padding: 1px 5px; border-radius: 4px; color: #e2e8f0; }

  .bar-wrap { margin-top: 6px; background: #0f172a; border-radius: 4px; height: 14px; position: relative; overflow: hidden; border: 1px solid #334155; }
  .bar-fill-hp { background: linear-gradient(90deg, #dc2626, #ef4444); height: 100%; transition: width 0.15s; }
  .bar-fill-mp { background: linear-gradient(90deg, #2563eb, #3b82f6); height: 100%; transition: width 0.15s; }
  .bar-text { position: absolute; inset: 0; font-size: 11px; line-height: 12px; text-align: center; font-weight: bold; text-shadow: 1px 1px 1px #000; }

  .currency-row { display: flex; justify-content: space-between; font-size: 11px; margin-top: 7px; padding-top: 5px; border-top: 1px solid #334155; flex-wrap: wrap; gap: 4px; }
  .squad-mini { margin-top: 6px; padding-top: 5px; border-top: 1px dashed #334155; font-size: 11px; display: flex; flex-direction: column; gap: 3px; }
  .squad-item { display: flex; justify-content: space-between; color: #cbd5e1; }
  .squad-item.dead { color: #f87171; opacity: 0.85; }
  .squad-item.empty { color: #64748b; font-style: italic; }
  .role-tag { font-size: 10px; padding: 0 4px; border-radius: 3px; margin-right: 4px; }
  .role-main { background: #f97316; color: #fff; }
  .role-back { background: #3b82f6; color: #fff; }
  .role-dead { background: #dc2626; color: #fff; }
  .role-empty { background: #334155; color: #94a3b8; }

  .hud-top-right {
    position: fixed; top: 12px; right: 12px; width: 225px;
    background: rgba(15, 22, 28, 0.93); border: 1px solid #334155;
    border-radius: 8px; padding: 8px; box-shadow: 0 4px 14px rgba(0,0,0,0.55); z-index: 10;
  }
  .map-header { display: flex; justify-content: space-between; font-size: 12px; color: #86efac; margin-bottom: 6px; font-weight: bold; }
  #minimap { width: 100%; height: 90px; background: #1e2b24; border: 1px solid #334155; border-radius: 4px; display: block; }
  .btn-group-3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 4px; margin-top: 6px; }
  .btn-ui {
    background: #1e293b; color: #e2e8f0; border: 1px solid #475569; border-radius: 4px;
    padding: 5px 4px; font-size: 11px; cursor: pointer; text-align: center; transition: 0.12s;
  }
  .btn-ui:hover { background: #334155; border-color: #94a3b8; }

  .hud-bottom-left {
    position: fixed; bottom: 52px; left: 12px; width: 390px; height: 155px;
    background: rgba(15, 23, 28, 0.88); border: 1px solid #334155;
    border-radius: 6px; padding: 8px; overflow-y: auto; font-size: 11.5px; line-height: 1.45; z-index: 10;
  }
  .log-sys { color: #38bdf8; }
  .log-bat { color: #e2e8f0; }
  .log-up { color: #facc15; font-weight: bold; }
  .log-drop { color: #c084fc; }
  .log-heal { color: #4ade80; }
  .log-dqm { color: #fb923c; font-weight: bold; }
  .log-boss { color: #f87171; font-weight: bold; }

  .hud-bottom-bar {
    position: fixed; bottom: 16px; left: 50%; transform: translateX(-50%);
    display: flex; align-items: center; gap: 6px;
    background: rgba(15, 22, 28, 0.94); border: 1px solid #334155;
    padding: 6px 10px; border-radius: 8px; white-space: nowrap; z-index: 10;
  }
  .skill-slot {
    min-width: 64px; padding: 4px 6px; background: #1e293b; border: 1px solid #475569;
    border-radius: 5px; text-align: center; font-size: 11px; cursor: pointer;
  }
  .skill-slot:hover { border-color: #facc15; }
  .skill-slot span { display: block; color: #94a3b8; font-size: 10px; }
  .btn-afk { background: #15803d; border: 1px solid #22c55e; color: #fff; font-weight: bold; padding: 6px 10px; border-radius: 5px; cursor: pointer; font-size: 12px; }
  .btn-afk.off { background: #334155; border-color: #64748b; color: #cbd5e1; }

  .exp-bar { position: fixed; bottom: 0; left: 0; right: 0; height: 14px; background: #0f172a; border-top: 1px solid #334155; z-index: 10; }
  .exp-fill { height: 100%; background: linear-gradient(90deg, #d97706, #f59e0b); width: 30%; transition: width 0.2s; }
  .exp-text { position: absolute; inset: 0; text-align: center; font-size: 10px; line-height: 13px; color: #fff; font-weight: bold; text-shadow: 1px 1px 1px #000; }

  .modal-backdrop { position: fixed; inset: 0; background: rgba(0,0,0,0.7); display: none; align-items: center; justify-content: center; z-index: 50; }
  .modal-box { width: 660px; max-width: 95vw; max-height: 88vh; overflow-y: auto; background: #111827; border: 1px solid #475569; border-radius: 10px; padding: 16px; }
  .modal-title { font-size: 16px; font-weight: bold; color: #facc15; margin-bottom: 10px; display: flex; justify-content: space-between; align-items: center; }
  .pet-card { background: #1e293b; border: 1px solid #334155; border-radius: 6px; padding: 8px 10px; margin-bottom: 8px; display: flex; justify-content: space-between; align-items: center; gap: 8px; }
  .pet-card-actions { display: flex; gap: 4px; flex-wrap: wrap; justify-content: flex-end; }
  .btn-sm { padding: 4px 7px; font-size: 11px; border-radius: 4px; border: 1px solid #64748b; background: #0f172a; color: #f8fafc; cursor: pointer; }
  .btn-sm:hover { background: #334155; }
  .btn-sm.active-main { background: #ea580c; border-color: #fb923c; }
  .btn-sm.active-back { background: #2563eb; border-color: #60a5fa; }
  .btn-sm.btn-revive { background: #15803d; border-color: #4ade80; color: #fff; font-weight: bold; }
  .btn-sm.btn-revive:hover { background: #16a34a; }
  .breed-box { background: #0f172a; border: 1px solid #334155; border-radius: 6px; padding: 10px; margin-top: 10px; font-size: 12px; }
  .preview-box { margin-top: 8px; padding: 8px; background: #172033; border: 1px dashed #4ade80; border-radius: 5px; color: #e2e8f0; }
  select { background: #1e293b; color: #fff; border: 1px solid #475569; padding: 4px; border-radius: 4px; max-width: 240px; }
  .shop-section-label { font-size: 12px; font-weight: bold; color: #94a3b8; margin: 10px 0 6px; border-bottom: 1px solid #334155; padding-bottom: 3px; }
  .shop-item { display: flex; justify-content: space-between; align-items: center; background: #1e293b; padding: 8px 10px; border-radius: 6px; margin-bottom: 7px; border: 1px solid #334155; gap: 10px; }
  .seed-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 7px; }
  .seed-grid .shop-item { margin-bottom: 0; }
  .btn-breed-disabled { background: #334155 !important; color: #94a3b8 !important; border-color: #475569 !important; cursor: not-allowed !important; }
  .lv-ready-badge { background: #15803d; color: #bbf7d0; font-size: 10px; padding: 1px 5px; border-radius: 3px; margin-left: 4px; }
  .lv-lock-badge { background: #7f1d1d; color: #fecaca; font-size: 10px; padding: 1px 5px; border-radius: 3px; margin-left: 4px; }
</style>
</head>
<body>

<canvas id="gameCanvas" tabindex="0"></canvas>

<div class="hud-top-left">
  <div class="row-between">
    <strong style="font-size:15px;">勇者鬥惡龍怪物仙境</strong>
    <span class="badge-lv" id="uiTamerLv">Lv.1</span>
  </div>
  <div class="sub-line" id="uiMainPetInfo">主戰：史萊姆【史萊姆系】+0 Lv.1/20</div>

  <div class="dqm-stats-grid">
    <div><span>攻擊 ATK</span><strong id="stAtk">12</strong></div>
    <div><span>守備 DEF</span><strong id="stDef">11</strong></div>
    <div><span>敏捷 AGL</span><strong id="stAgl">15</strong></div>
    <div><span>賢さ INT</span><strong id="stInt">12</strong></div>
  </div>

  <div class="skill-tags" id="uiSkillTags"></div>

  <div class="bar-wrap">
    <div class="bar-fill-hp" id="uiHpBar" style="width:100%"></div>
    <div class="bar-text" id="uiHpText">HP 28 / 28</div>
  </div>
  <div class="bar-wrap" style="margin-top:4px;">
    <div class="bar-fill-mp" id="uiMpBar" style="width:100%"></div>
    <div class="bar-text" id="uiMpText">MP 14 / 14</div>
  </div>

  <div class="currency-row">
    <span>銀幣 <strong style="color:#facc15" id="uiGold">800</strong></span>
    <span>燻肉 <strong style="color:#fb923c" id="uiMeat1">3</strong></span>
    <span>霜降肉 <strong style="color:#f472b6" id="uiMeat2">1</strong></span>
    <span>復活葉 <strong style="color:#4ade80" id="uiLeaf">2</strong></span>
    <span>思念 <strong style="color:#c084fc" id="uiSoul">5</strong></span>
    <span>鑰匙 <strong style="color:#38bdf8" id="uiKeys">0/1</strong></span>
  </div>

  <div class="squad-mini" id="uiSquadMini"></div>
</div>

<div class="hud-top-right">
  <div class="map-header">
    <span>旅行之門・旅立之扉</span>
    <span id="uiCoords">(240, 340)</span>
  </div>
  <canvas id="minimap" width="205" height="90"></canvas>
  <div class="btn-group-3">
    <button class="btn-ui" onclick="openModal('petModal')">配合/編隊</button>
    <button class="btn-ui" onclick="openModal('shopModal')">道具商店</button>
    <button class="btn-ui" onclick="healFull()">神父回復</button>
    <button class="btn-ui" style="grid-column: span 3; border-color:#facc15; color:#fde047;" onclick="openModal('guideModal')">📖 配合指南（族系×族系 全表）</button>
  </div>
</div>

<div class="hud-bottom-left" id="battleLog"></div>

<div class="hud-bottom-bar">
  <div class="skill-slot" onclick="throwMeat(1)"><span>丟肉收服</span><strong style="color:#fb923c">燻肉</strong></div>
  <div class="skill-slot" onclick="throwMeat(2)"><span>高級收服</span><strong style="color:#f472b6">霜降肉</strong></div>
  <div class="skill-slot" onclick="useReviveLeaf()"><span>復活陣亡</span><strong style="color:#4ade80">世界樹葉</strong></div>
  <div class="skill-slot" onclick="manualCast(0)"><span>咒文1</span><strong id="slot0">火球術</strong></div>
  <div class="skill-slot" onclick="manualCast(1)"><span>咒文2</span><strong id="slot1">治癒術</strong></div>
  <span style="font-size:12px; color:#cbd5e1;" id="uiTactic">珍惜生命</span>
  <button class="btn-ui" onclick="toggleTactic()">切作戰</button>
  <button class="btn-afk" id="btnAfk" onclick="toggleAfk()">● 掛機中 (AFK)</button>
</div>

<div class="exp-bar">
  <div class="exp-fill" id="uiExpBar"></div>
  <div class="exp-text" id="uiExpText">EXP 0 / 60</div>
</div>

<div class="modal-backdrop" id="petModal">
  <div class="modal-box">
    <div class="modal-title">
      <span>配合神殿與 3 寵編隊（雙方須達 Lv.20 才可配合）</span>
      <button class="btn-sm" onclick="closeModal('petModal')">關閉</button>
    </div>
    <div style="font-size:12px; color:#94a3b8; margin-bottom:8px;">
      規則：<strong>雙方怪物皆須練到 Lv.20 以上</strong>才可進行配合！子代 <strong>＋值＝血統＋值＋對象＋值＋1</strong>；同族配合可進化階級、跨族配合誕生合成種。詳細規則見右上「📖 配合指南」。陣亡的夥伴可直接使用<strong>世界樹葉（復活葉）</strong>原地滿血復活。
    </div>
    <div id="petListContainer"></div>

    <div class="breed-box">
      <strong style="color:#4ade80;">🧬 怪獸爺爺配合所（需求：雙方 Lv.20+ ＆ 300 銀幣）</strong>
      <div style="display:flex; gap:8px; align-items:center; margin-top:8px; flex-wrap:wrap;">
        <div>
          <div style="font-size:11px; color:#94a3b8;">血統（第一隻，需 Lv.20+）</div>
          <select id="breedParentA" onchange="updateBreedPreview()"></select>
        </div>
        <span style="margin-top:14px;">+</span>
        <div>
          <div style="font-size:11px; color:#94a3b8;">對象（第二隻，需 Lv.20+）</div>
          <select id="breedParentB" onchange="updateBreedPreview()"></select>
        </div>
        <button id="btnDoBreed" class="btn-ui" style="background:#16a34a; color:#fff; margin-top:14px; padding:6px 10px;" onclick="doBreed()">執行配合</button>
      </div>
      <div class="preview-box" id="breedPreview">選擇兩隻達到 Lv.20 的怪物以預覽配合結果...</div>
    </div>
  </div>
</div>

<div class="modal-backdrop" id="shopModal">
  <div class="modal-box">
    <div class="modal-title">
      <span>大樹之國道具屋（銀幣：<span id="shopGold">800</span>｜特技思念：<span id="shopSoul" style="color:#c084fc;">5</span>）</span>
      <button class="btn-sm" onclick="closeModal('shopModal')">關閉</button>
    </div>

    <div class="shop-section-label">💰 銀幣商店（肉塊與復活葉）</div>
    <div class="shop-item">
      <div>
        <strong style="color:#fb923c;">燻肉（くんせいにく）</strong>
        <div style="font-size:11px; color:#94a3b8;">戰鬥中丟給野生怪物，提高打倒後的收服機率（+15%）</div>
      </div>
      <button class="btn-ui" onclick="buyItem('meat1', 120)">120 銀幣購買</button>
    </div>
    <div class="shop-item">
      <div>
        <strong style="color:#f472b6;">霜降肉（しもふりにく）</strong>
        <div style="font-size:11px; color:#94a3b8;">頂級肉塊！丟出後大幅提高成為夥伴的機率（+45%）</div>
      </div>
      <button class="btn-ui" onclick="buyItem('meat2', 450)">450 銀幣購買</button>
    </div>
    <div class="shop-item">
      <div>
        <strong style="color:#4ade80;">世界樹葉・復活葉（せかいじゅのは）</strong>
        <div style="font-size:11px; color:#94a3b8;">隨時復活 1 隻陣亡的怪物夥伴並恢復 100% HP 與 MP（持有：<span id="shopLeaf">2</span>）</div>
      </div>
      <button class="btn-ui" style="border-color:#4ade80; color:#bbf7d0;" onclick="buyItem('leaf', 200)">200 銀幣購買</button>
    </div>

    <div class="shop-section-label">🌱 特技思念交換所（各種能力種子均需消耗 10 個特技思念，購買後立即強化主戰怪物）</div>
    <div class="seed-grid">
      <div class="shop-item">
        <div>
          <strong style="color:#f87171;">力量種子（ちからのたね）</strong>
          <div style="font-size:11px; color:#94a3b8;">主戰怪物永久 <strong>ATK +1</strong></div>
        </div>
        <button class="btn-ui" style="border-color:#a855f7; color:#e9d5ff;" onclick="buySeed('atk')">10 思念購買</button>
      </div>
      <div class="shop-item">
        <div>
          <strong style="color:#60a5fa;">守護種子（まもりのたね）</strong>
          <div style="font-size:11px; color:#94a3b8;">主戰怪物永久 <strong>DEF +1</strong></div>
        </div>
        <button class="btn-ui" style="border-color:#a855f7; color:#e9d5ff;" onclick="buySeed('def')">10 思念購買</button>
      </div>
      <div class="shop-item">
        <div>
          <strong style="color:#c084fc;">聰明種子（かしこさのたね）</strong>
          <div style="font-size:11px; color:#94a3b8;">主戰怪物永久 <strong>INT +1</strong></div>
        </div>
        <button class="btn-ui" style="border-color:#a855f7; color:#e9d5ff;" onclick="buySeed('int')">10 思念購買</button>
      </div>
      <div class="shop-item">
        <div>
          <strong style="color:#4ade80;">生命種子（いのちのきのみ）</strong>
          <div style="font-size:11px; color:#94a3b8;">主戰怪物永久 <strong>最大 HP +5</strong></div>
        </div>
        <button class="btn-ui" style="border-color:#a855f7; color:#e9d5ff;" onclick="buySeed('hp')">10 思念購買</button>
      </div>
      <div class="shop-item" style="grid-column: span 2;">
        <div>
          <strong style="color:#38bdf8;">魔力種子（ふしぎなきのみ）</strong>
          <div style="font-size:11px; color:#94a3b8;">主戰怪物永久 <strong>最大 MP +5</strong></div>
        </div>
        <button class="btn-ui" style="border-color:#a855f7; color:#e9d5ff;" onclick="buySeed('mp')">10 思念購買</button>
      </div>
    </div>
  </div>
</div>

<div class="modal-backdrop" id="guideModal">
  <div class="modal-box">
    <div class="modal-title">
      <span>📖 配合指南（九大族系 × 族系 全表）</span>
      <button class="btn-sm" onclick="closeModal('guideModal')">關閉</button>
    </div>
    <div id="guideContent" style="font-size:12px; line-height:1.55;"></div>
  </div>
</div>

<script>
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');
const miniCanvas = document.getElementById('minimap');
const miniCtx = miniCanvas.getContext('2d');

function resizeCanvas() {
  canvas.width = window.innerWidth || 1280;
  canvas.height = window.innerHeight || 720;
}
window.addEventListener('resize', resizeCanvas);
resizeCanvas();

const WORLD_W = 2200;
const WORLD_H = 1500;
const TOWN_BOUND_X = 430;
const SPAWN_X = 240;
const SPAWN_Y = 340;
const MIN_BREED_LV = 20;
const MAX_STAGE_KEYS = 1;

// >>> BREED_DATA_START
// ==================== 九大族系 × 配合資料庫 ====================
// 系統規則致敬 GBC《怪物仙境》：族系×族系配合表、同族進化、＋值累積、特殊配合。
// 所有怪物名稱、咒文皆為本作原創，不含原作素材。
const FAMILY_LIST = ['史萊姆系', '龍系', '獸系', '鳥系', '植物系', '蟲系', '惡魔系', '僵屍系', '物質系'];

const FAMILY_DB = {
  '史萊姆系': {
    color: '#38bdf8', eye: '#0f172a',
    base: { hp: 28, mp: 14, atk: 12, def: 11, agl: 15, int: 12 },
    growth: { hp: 5, mp: 3, atk: 3, def: 3, agl: 4, int: 3 },
    learnset: [
      { lv: 1, reqInt: 0, skill: '火球術' },
      { lv: 5, reqInt: 20, skill: '治癒術' },
      { lv: 10, reqInt: 45, skill: '烈焰衝擊' },
      { lv: 15, reqInt: 62, skill: '高階治癒' },
      { lv: 20, reqInt: 85, skill: '業火煉獄' }
    ]
  },
  '龍系': {
    color: '#ef4444', eye: '#fef08a',
    base: { hp: 42, mp: 10, atk: 20, def: 16, agl: 10, int: 10 },
    growth: { hp: 7, mp: 2, atk: 5, def: 4, agl: 3, int: 3 },
    learnset: [
      { lv: 1, reqInt: 0, skill: '火球術' },
      { lv: 6, reqInt: 26, skill: '冰錐刺' },
      { lv: 12, reqInt: 52, skill: '龍息爆炎' },
      { lv: 18, reqInt: 80, skill: '落雷風暴' },
      { lv: 24, reqInt: 115, skill: '龍神滅擊' }
    ]
  },
  '獸系': {
    color: '#f97316', eye: '#ffffff',
    base: { hp: 36, mp: 8, atk: 17, def: 12, agl: 16, int: 8 },
    growth: { hp: 6, mp: 2, atk: 4, def: 3, agl: 4, int: 2 },
    learnset: [
      { lv: 1, reqInt: 0, skill: '風刃術' },
      { lv: 6, reqInt: 24, skill: '碎岩擊' },
      { lv: 12, reqInt: 50, skill: '烈焰衝擊' },
      { lv: 18, reqInt: 78, skill: '颶風斬' }
    ]
  },
  '鳥系': {
    color: '#7dd3fc', eye: '#ffffff',
    base: { hp: 26, mp: 10, atk: 14, def: 10, agl: 20, int: 11 },
    growth: { hp: 4, mp: 3, atk: 3, def: 3, agl: 5, int: 3 },
    learnset: [
      { lv: 1, reqInt: 0, skill: '風刃術' },
      { lv: 6, reqInt: 24, skill: '雷擊術' },
      { lv: 12, reqInt: 48, skill: '颶風斬' },
      { lv: 18, reqInt: 78, skill: '落雷風暴' }
    ]
  },
  '植物系': {
    color: '#4ade80', eye: '#fde047',
    base: { hp: 34, mp: 18, atk: 12, def: 14, agl: 7, int: 15 },
    growth: { hp: 6, mp: 5, atk: 3, def: 4, agl: 2, int: 4 },
    learnset: [
      { lv: 1, reqInt: 0, skill: '治癒術' },
      { lv: 6, reqInt: 24, skill: '毒爆孢' },
      { lv: 12, reqInt: 50, skill: '高階治癒' },
      { lv: 18, reqInt: 80, skill: '深淵黑霧' }
    ]
  },
  '蟲系': {
    color: '#a3e635', eye: '#0f172a',
    base: { hp: 30, mp: 12, atk: 15, def: 12, agl: 14, int: 10 },
    growth: { hp: 5, mp: 3, atk: 4, def: 3, agl: 4, int: 3 },
    learnset: [
      { lv: 1, reqInt: 0, skill: '毒爆孢' },
      { lv: 6, reqInt: 24, skill: '風刃術' },
      { lv: 12, reqInt: 48, skill: '冰錐刺' },
      { lv: 18, reqInt: 78, skill: '深淵黑霧' }
    ]
  },
  '惡魔系': {
    color: '#a855f7', eye: '#fca5a5',
    base: { hp: 30, mp: 20, atk: 14, def: 12, agl: 13, int: 16 },
    growth: { hp: 5, mp: 5, atk: 4, def: 3, agl: 3, int: 5 },
    learnset: [
      { lv: 1, reqInt: 0, skill: '暗影彈' },
      { lv: 6, reqInt: 26, skill: '雷擊術' },
      { lv: 12, reqInt: 52, skill: '深淵黑霧' },
      { lv: 18, reqInt: 82, skill: '業火煉獄' }
    ]
  },
  '僵屍系': {
    color: '#94a3b8', eye: '#0f172a',
    base: { hp: 40, mp: 10, atk: 15, def: 10, agl: 8, int: 9 },
    growth: { hp: 7, mp: 2, atk: 3, def: 3, agl: 2, int: 3 },
    learnset: [
      { lv: 1, reqInt: 0, skill: '暗影彈' },
      { lv: 6, reqInt: 22, skill: '腐蝕之息' },
      { lv: 12, reqInt: 46, skill: '毒爆孢' },
      { lv: 18, reqInt: 76, skill: '深淵黑霧' }
    ]
  },
  '物質系': {
    color: '#d6d3d1', eye: '#0f172a',
    base: { hp: 38, mp: 8, atk: 16, def: 20, agl: 7, int: 8 },
    growth: { hp: 6, mp: 2, atk: 4, def: 5, agl: 2, int: 2 },
    learnset: [
      { lv: 1, reqInt: 0, skill: '冰錐刺' },
      { lv: 6, reqInt: 22, skill: '碎岩擊' },
      { lv: 12, reqInt: 46, skill: '冰風暴' },
      { lv: 18, reqInt: 76, skill: '落雷風暴' }
    ]
  }
};

const SKILL_DB = {
  '火球術': { type: 'magic', base: 14, scale: 0.25, mp: 2, color: '#fb923c' },
  '烈焰衝擊': { type: 'magic', base: 75, scale: 0.55, mp: 4, color: '#f97316' },
  '業火煉獄': { type: 'magic', base: 185, scale: 0.85, mp: 10, color: '#ef4444', aoe: true },
  '冰錐刺': { type: 'magic', base: 30, scale: 0.35, mp: 3, color: '#7dd3fc' },
  '冰風暴': { type: 'magic', base: 110, scale: 0.6, mp: 6, color: '#38bdf8', aoe: true },
  '雷擊術': { type: 'magic', base: 45, scale: 0.4, mp: 3, color: '#facc15' },
  '落雷風暴': { type: 'magic', base: 170, scale: 0.8, mp: 10, color: '#fde047', aoe: true },
  '風刃術': { type: 'magic', base: 22, scale: 0.3, mp: 2, color: '#a7f3d0' },
  '颶風斬': { type: 'magic', base: 100, scale: 0.55, mp: 5, color: '#34d399', aoe: true },
  '暗影彈': { type: 'magic', base: 28, scale: 0.32, mp: 2, color: '#a78bfa' },
  '深淵黑霧': { type: 'magic', base: 160, scale: 0.75, mp: 9, color: '#8b5cf6', aoe: true },
  '毒爆孢': { type: 'magic', base: 55, scale: 0.45, mp: 4, color: '#a3e635', aoe: true },
  '腐蝕之息': { type: 'magic', base: 70, scale: 0.5, mp: 4, color: '#84cc16' },
  '碎岩擊': { type: 'magic', base: 60, scale: 0.45, mp: 4, color: '#d6d3d1' },
  '龍息爆炎': { type: 'magic', base: 95, scale: 0.5, mp: 6, color: '#f87171' },
  '龍神滅擊': { type: 'magic', base: 220, scale: 0.9, mp: 12, color: '#dc2626' },
  '治癒術': { type: 'heal', base: 35, scale: 0.6, mp: 3, color: '#4ade80' },
  '高階治癒': { type: 'heal', base: 95, scale: 0.9, mp: 6, color: '#22c55e' },
  '聖癒之光': { type: 'heal', base: 260, scale: 1.2, mp: 10, color: '#10b981' }
};

// 跨族配合表：族系A|族系B → [誕生種, 顏色]
const CROSS_TABLE = {
  '史萊姆系|龍系': ['龍角水靈', '#22d3ee'],
  '史萊姆系|獸系': ['斑紋水靈', '#2dd4bf'],
  '史萊姆系|鳥系': ['翼水靈', '#7dd3fc'],
  '史萊姆系|植物系': ['苔球水靈', '#34d399'],
  '史萊姆系|蟲系': ['螺殼水靈', '#a3e635'],
  '史萊姆系|惡魔系': ['騎殼水靈', '#818cf8'],
  '史萊姆系|僵屍系': ['泡泡水靈', '#67e8f9'],
  '史萊姆系|物質系': ['箱形水靈', '#94a3b8'],
  '龍系|獸系': ['龜甲龍', '#f97316'],
  '龍系|鳥系': ['翼齒龍', '#fb923c'],
  '龍系|植物系': ['氣囊龍', '#a3e635'],
  '龍系|蟲系': ['精靈幼龍', '#86efac'],
  '龍系|惡魔系': ['鱗角魔龍', '#c084fc'],
  '龍系|僵屍系': ['毒牙蜥怪', '#9ca3af'],
  '龍系|物質系': ['劍背龍', '#e5e7eb'],
  '獸系|鳥系': ['蝠翼貓', '#fb7185'],
  '獸系|植物系': ['草原鼠', '#d9f99d'],
  '獸系|蟲系': ['蟲繭獸', '#fcd34d'],
  '獸系|惡魔系': ['獠牙魔獸', '#a78bfa'],
  '獸系|僵屍系': ['亡靈獵犬', '#94a3b8'],
  '獸系|物質系': ['岩甲犛牛', '#a8a29e'],
  '鳥系|植物系': ['花冠翠鳥', '#4ade80'],
  '鳥系|蟲系': ['鴨嘴蟲鳥', '#bef264'],
  '鳥系|惡魔系': ['鴉嘴惡鳥', '#8b5cf6'],
  '鳥系|僵屍系': ['冥鴉', '#6b7280'],
  '鳥系|物質系': ['霧羽鷲', '#cbd5e1'],
  '植物系|蟲系': ['球仙人掌', '#84cc16'],
  '植物系|惡魔系': ['蘋果小惡魔', '#f472b6'],
  '植物系|僵屍系': ['蕈菇僵體', '#71717a'],
  '植物系|物質系': ['琥珀草', '#fbbf24'],
  '蟲系|惡魔系': ['單眼蟲魔', '#a855f7'],
  '蟲系|僵屍系': ['腐殼幼蟲', '#78716c'],
  '蟲系|物質系': ['鐵剪甲蟲', '#d4d4d8'],
  '惡魔系|僵屍系': ['骷髏騎士', '#e2e8f0'],
  '惡魔系|物質系': ['地獄獸', '#dc2626'],
  '僵屍系|物質系': ['幽靈壺', '#93c5fd']
};

// 同族進化鏈：基礎種 → 進化種（子代＋值達門檻）→ 最終種
const FAMILY_CHAIN = {
  '史萊姆系': [{ name: '史萊姆', req: 0 }, { name: '圓滾王', req: 3 }, { name: '黃金圓滾王', req: 8 }],
  '龍系': [{ name: '小龍崽', req: 0 }, { name: '烈焰飛龍', req: 3 }, { name: '古代龍王', req: 8 }],
  '獸系': [{ name: '毛球獸', req: 0 }, { name: '獠牙獸王', req: 3 }, { name: '蒼穹獸王', req: 8 }],
  '鳥系': [{ name: '絨羽鳥', req: 0 }, { name: '雷羽鳥', req: 3 }, { name: '不滅焰凰', req: 8 }],
  '植物系': [{ name: '芽芽草', req: 0 }, { name: '食人藤蔓', req: 3 }, { name: '世界樹苗', req: 8 }],
  '蟲系': [{ name: '甲殼蟲', req: 0 }, { name: '鋼剪蟲后', req: 3 }, { name: '幻光蝶后', req: 8 }],
  '惡魔系': [{ name: '小魔僕', req: 0 }, { name: '深淵魔侯', req: 3 }, { name: '墮天魔尊', req: 8 }],
  '僵屍系': [{ name: '朽殼怪', req: 0 }, { name: '疫沼屍王', req: 3 }, { name: '白骨魔王', req: 8 }],
  '物質系': [{ name: '泥偶兵', req: 0 }, { name: '岩甲巨人', req: 3 }, { name: '星鋼魔像', req: 8 }]
};

// 特殊配合：指定的兩隻最終種配合 → 傳說級「？？？系」
const SPECIAL_BREEDS = {
  '黃金圓滾王|古代龍王': '創世龍神',
  '不滅焰凰|墮天魔尊': '混沌魔帝',
  '白骨魔王|星鋼魔像': '亡國靈帝'
};

function blendStats(a, b, mult = 1) {
  const out = {};
  for (const k of Object.keys(a)) out[k] = Math.round(((a[k] + b[k]) / 2) * mult);
  return out;
}

function mergeLearnsets(fa, fb) {
  const map = new Map();
  FAMILY_DB[fa].learnset.forEach(e => map.set(e.skill, { ...e }));
  FAMILY_DB[fb].learnset.forEach(e => { if (!map.has(e.skill)) map.set(e.skill, { ...e }); });
  return Array.from(map.values()).sort((x, y) => x.lv - y.lv).slice(0, 5);
}

function buildSpeciesDB() {
  const db = {};
  FAMILY_LIST.forEach(fam => {
    const f = FAMILY_DB[fam];
    FAMILY_CHAIN[fam].forEach((tier, ti) => {
      const m = [1, 1.7, 2.6][ti];
      const gm = [1, 1.35, 1.75][ti];
      const s = (v) => Math.round(v * m);
      db[tier.name] = {
        family: fam, color: f.color, eye: f.eye,
        base: { hp: s(f.base.hp), mp: s(f.base.mp), atk: s(f.base.atk), def: s(f.base.def), agl: s(f.base.agl), int: s(f.base.int) },
        growth: { hp: Math.round(f.growth.hp * gm), mp: Math.round(f.growth.mp * gm), atk: Math.round(f.growth.atk * gm), def: Math.round(f.growth.def * gm), agl: Math.round(f.growth.agl * gm), int: Math.round(f.growth.int * gm) },
        learnset: f.learnset
      };
    });
  });
  for (const [key, entry] of Object.entries(CROSS_TABLE)) {
    const [fa, fb] = key.split('|');
    const mk = (name, bMult, gMult, color) => {
      db[name] = {
        family: fa, color, eye: '#0f172a',
        base: blendStats(FAMILY_DB[fa].base, FAMILY_DB[fb].base, bMult),
        growth: blendStats(FAMILY_DB[fa].growth, FAMILY_DB[fb].growth, gMult),
        learnset: mergeLearnsets(fa, fb)
      };
    };
    mk(entry[0], 1.1, 1, entry[1]);
    mk(`${entry[0]}·改`, 1.45, 1.15, '#fbbf24');
  }
  const specialDefs = {
    '創世龍神': { color: '#fde047', base: { hp: 95, mp: 60, atk: 42, def: 38, agl: 36, int: 44 }, growth: { hp: 12, mp: 8, atk: 9, def: 8, agl: 8, int: 9 } },
    '混沌魔帝': { color: '#c026d3', base: { hp: 88, mp: 70, atk: 40, def: 36, agl: 40, int: 46 }, growth: { hp: 11, mp: 9, atk: 9, def: 8, agl: 9, int: 10 } },
    '亡國靈帝': { color: '#e2e8f0', base: { hp: 100, mp: 55, atk: 44, def: 40, agl: 30, int: 40 }, growth: { hp: 13, mp: 8, atk: 9, def: 9, agl: 7, int: 9 } }
  };
  const legendSkills = [
    { lv: 1, reqInt: 0, skill: '龍神滅擊' },
    { lv: 1, reqInt: 0, skill: '業火煉獄' },
    { lv: 1, reqInt: 0, skill: '落雷風暴' },
    { lv: 1, reqInt: 0, skill: '深淵黑霧' },
    { lv: 1, reqInt: 0, skill: '聖癒之光' }
  ];
  for (const [name, d] of Object.entries(specialDefs)) {
    db[name] = { family: '？？？系', color: d.color, eye: '#0f172a', base: d.base, growth: d.growth, learnset: legendSkills };
  }
  return db;
}
const DQM_SPECIES = buildSpeciesDB();

function sameFamilyResult(fam, childPlus, parentNames) {
  const chain = FAMILY_CHAIN[fam];
  let parentTier = -1;
  chain.forEach((t, i) => { if (parentNames.includes(t.name)) parentTier = Math.max(parentTier, i); });
  let best = null;
  for (let i = parentTier + 1; i < chain.length; i++) {
    if (chain[i].req <= childPlus) best = chain[i].name;
  }
  if (!best) return parentTier >= 0 ? chain[parentTier].name : chain[0].name;
  return best;
}

// 配合判定：特殊配合 → 同族進化 → 跨族合成（＋值達 4 誕生「·改」強化種）
function resolveBreedSpecies(parentA, parentB) {
  const childPlus = parentA.plus + parentB.plus + 1;
  const sk1 = `${parentA.species}|${parentB.species}`;
  if (SPECIAL_BREEDS[sk1]) return SPECIAL_BREEDS[sk1];
  const sk2 = `${parentB.species}|${parentA.species}`;
  if (SPECIAL_BREEDS[sk2]) return SPECIAL_BREEDS[sk2];

  const spA = DQM_SPECIES[parentA.species] || DQM_SPECIES['史萊姆'];
  const spB = DQM_SPECIES[parentB.species] || DQM_SPECIES['史萊姆'];
  const famA = spA.family, famB = spB.family;

  if (famA === famB) return sameFamilyResult(famA, childPlus, [parentA.species, parentB.species]);

  const ia = FAMILY_LIST.indexOf(famA), ib = FAMILY_LIST.indexOf(famB);
  if (ia === -1 || ib === -1) {
    return spA.family === '？？？系' ? parentA.species : parentB.species;
  }
  const i = Math.min(ia, ib), j = Math.max(ia, ib);
  const crossName = CROSS_TABLE[`${FAMILY_LIST[i]}|${FAMILY_LIST[j]}`][0];
  return childPlus >= 4 ? `${crossName}·改` : crossName;
}

function getBreedHint(pA, pB) {
  const childPlus = pA.plus + pB.plus + 1;
  const spA = DQM_SPECIES[pA.species] || {};
  const spB = DQM_SPECIES[pB.species] || {};
  if (!spA.family || !spB.family || spA.family !== spB.family) return null;
  const chain = FAMILY_CHAIN[spA.family];
  let parentTier = -1;
  chain.forEach((t, i) => { if ([pA.species, pB.species].includes(t.name)) parentTier = Math.max(parentTier, i); });
  const next = chain[parentTier + 1];
  if (next && childPlus < next.req) {
    return `同族配合：子代目前 +${childPlus}，再累積到 +${next.req} 以上即可誕生「${next.name}」！（＋值＝雙親＋值總和＋1，重複配合可養＋值）`;
  }
  return null;
}
// <<< BREED_DATA_END

function createDqmMonster(speciesName, plus = 0, inheritedSkills = null, initStats = null) {
  const sp = DQM_SPECIES[speciesName] || DQM_SPECIES['史萊姆'];
  const stats = initStats || { ...sp.base };
  const baseSkills = sp.learnset.filter(x => x.lv <= 1).map(x => x.skill);
  const skills = Array.from(new Set([...(inheritedSkills || []), ...baseSkills])).slice(0, 8);
  const maxLv = Math.min(99, 20 + plus * 5);
  return {
    id: game.nextPetId++,
    species: speciesName,
    name: speciesName,
    family: sp.family,
    plus,
    lv: 1,
    maxLv,
    exp: 0,
    maxExp: 35,
    hp: stats.hp,
    maxHp: stats.hp,
    mp: stats.mp,
    maxMp: stats.mp,
    atk: stats.atk,
    def: stats.def,
    agl: stats.agl,
    int: stats.int,
    skills,
    color: sp.color,
    eye: sp.eye
  };
}

// ==================== 遊戲狀態：初始僅 1 隻史萊姆開局 ====================
const game = {
  tamer: { x: SPAWN_X, y: SPAWN_Y, lv: 1, exp: 0, maxExp: 60, speed: 195 },
  clickTarget: null,
  gold: 800,
  meat1: 3,
  meat2: 1,
  leaf: 2,
  soul: 5,
  hasGateKey: false,
  afk: true,
  tactic: 'heal',
  keys: {},
  nextPetId: 1,
  pets: [],
  mainPetId: 1,
  backPetIds: [],
  mainEntity: { x: SPAWN_X + 34, y: SPAWN_Y, cd: 0, healCd: 0 },
  tamerTrail: [],
  backEntities: [
    { x: SPAWN_X - 24, y: SPAWN_Y - 10, cd: 0.4 },
    { x: SPAWN_X - 48, y: SPAWN_Y + 10, cd: 0.9 }
  ],
  monsters: [],
  aoeRings: [],
  floatingTexts: []
};

game.pets.push(createDqmMonster('史萊姆', 0));
game.mainPetId = game.pets[0].id;
game.backPetIds = [];

const logEl = document.getElementById('battleLog');
function addLog(text, cls = 'log-bat') {
  const div = document.createElement('div');
  div.className = cls;
  div.textContent = text;
  logEl.appendChild(div);
  if (logEl.children.length > 85) logEl.removeChild(logEl.firstChild);
  logEl.scrollTop = logEl.scrollHeight;
}

function addFloatText(x, y, text, color = '#fff') {
  game.floatingTexts.push({ x, y, text, color, life: 1.05 });
}

function addAoeRing(x, y, radius, color) {
  game.aoeRings.push({ x, y, radius, color, life: 0.45, maxLife: 0.45 });
}

function calcDqmDamage(attacker, defenderDef, skillName = null) {
  if (!skillName || !SKILL_DB[skillName]) {
    const base = Math.max(1, Math.floor(attacker.atk / 2 - defenderDef / 4));
    const variance = 0.875 + Math.random() * 0.25;
    return Math.max(1, Math.round(base * variance));
  }
  const sk = SKILL_DB[skillName];
  const val = sk.base + Math.floor((attacker.int || 20) * sk.scale);
  return Math.max(3, Math.round(val * (0.9 + Math.random() * 0.2)));
}

function spawnMonsters() {
  while (game.monsters.length < 18) {
    const isBoss = Math.random() < 0.08 && !game.monsters.some(m => m.isBoss);
    if (isBoss) {
      game.monsters.push({
        species: '圓滾王',
        name: '【門主】圓滾王',
        lv: 18,
        hp: 1350,
        maxHp: 1350,
        atk: 68,
        def: 54,
        agl: 30,
        int: 72,
        exp: 420,
        gold: 500,
        color: '#3b82f6',
        size: 40,
        isBoss: true,
        meatBonus: 0,
        x: 780 + Math.random() * (WORLD_W - 920),
        y: 180 + Math.random() * (WORLD_H - 360),
        atkCd: 1.4,
        healCd: 4.5,
        aoeCd: 3.8
      });
    } else {
      // 九大族系棲地：依照 x 座標分區出生對應族系怪物
      const x = 520 + Math.random() * (WORLD_W - 620);
      const fam = FAMILY_LIST[Math.min(8, Math.floor(((x - 520) / (WORLD_W - 620)) * 9))];
      const elite = Math.random() < 0.12;
      const spName = FAMILY_CHAIN[fam][elite ? 1 : 0].name;
      const sp = DQM_SPECIES[spName];
      const lv = elite ? 8 + Math.floor(Math.random() * 5) : 1 + Math.floor(Math.random() * 4);
      const pow = 1 + lv * 0.09;
      const wildHp = Math.round(sp.base.hp * 1.2 * pow);
      game.monsters.push({
        species: spName, name: (elite ? '【精英】' : '') + spName, lv,
        hp: wildHp, maxHp: wildHp,
        atk: Math.round(sp.base.atk * pow), def: Math.round(sp.base.def * pow),
        agl: sp.base.agl, int: Math.round(sp.base.int * pow),
        exp: 20 + lv * 9, gold: 30 + lv * 12,
        color: sp.color, size: elite ? 30 : 22, isBoss: false, meatBonus: 0,
        x, y: 120 + Math.random() * (WORLD_H - 240),
        atkCd: 1.4
      });
    }
  }
}

function getMainPet() {
  return game.pets.find(p => p.id === game.mainPetId) || game.pets[0];
}
function getBackPets() {
  return game.backPetIds.map(id => game.pets.find(p => p.id === id)).filter(Boolean);
}

// ==================== 復活葉（世界樹葉）使用邏輯 ====================
function useReviveLeaf(targetPetId = null) {
  if (game.leaf <= 0) {
    addLog('[提示] 復活葉（世界樹葉）已用完，請至道具商店購買！', 'log-sys');
    return false;
  }

  let target = null;
  if (targetPetId !== null) {
    target = game.pets.find(p => p.id === targetPetId && p.hp <= 0);
  } else {
    const squad = [getMainPet(), ...getBackPets()].filter(Boolean);
    target = squad.find(p => p.hp <= 0) || game.pets.find(p => p.hp <= 0);
  }

  if (!target) {
    addLog('[提示] 目前沒有戰鬥不能（陣亡）的怪物夥伴！', 'log-sys');
    return false;
  }

  game.leaf -= 1;
  target.hp = target.maxHp;
  target.mp = target.maxMp;

  let fxX = game.tamer.x;
  let fxY = game.tamer.y - 24;
  if (target.id === game.mainPetId) {
    fxX = game.mainEntity.x;
    fxY = game.mainEntity.y - 24;
  } else {
    const bIdx = game.backPetIds.indexOf(target.id);
    if (bIdx !== -1 && game.backEntities[bIdx]) {
      fxX = game.backEntities[bIdx].x;
      fxY = game.backEntities[bIdx].y - 24;
    }
  }

  addFloatText(fxX, fxY, '🌿 世界樹葉復活！', '#4ade80');
  addLog(`[復活葉] 使用了「世界樹葉」！${target.name}（Lv.${target.lv}）滿血復活（HP/MP 100% 恢復，剩餘復活葉 ${game.leaf} 片）！`, 'log-heal');
  return true;
}

// ==================== 獨立扣血與出戰怪物全滅（3隻上限）銀幣減半回重生點 ====================
function applyPetDamage(pet, ent, rawDmg, labelPrefix = '-', color = '#f87171') {
  if (!pet || pet.hp <= 0) return;
  pet.hp = Math.max(0, pet.hp - rawDmg);
  if (ent) addFloatText(ent.x, ent.y - 20, `${labelPrefix}${rawDmg}`, color);

  if (pet.hp === 0) {
    addLog(`[戰鬥不能] ${pet.name} 倒下了！（可使用「復活葉」或找神父復活）`, 'log-boss');
    if (ent) addFloatText(ent.x, ent.y - 34, '💀 戰鬥不能！', '#ef4444');
    checkFullPartyWipe();
  }
}

function checkFullPartyWipe() {
  const squad = [getMainPet(), ...getBackPets()].filter(Boolean).slice(0, 3);
  if (squad.length === 0) return;
  const allDead = squad.every(p => p.hp <= 0);
  if (!allDead) return;

  const lostGold = Math.floor(game.gold / 2);
  game.gold = Math.max(0, game.gold - lostGold);

  game.tamer.x = SPAWN_X;
  game.tamer.y = SPAWN_Y;
  game.clickTarget = null;
  game.tamerTrail = [];

  game.mainEntity.x = SPAWN_X + 34;
  game.mainEntity.y = SPAWN_Y;
  game.backEntities[0].x = SPAWN_X - 24;
  game.backEntities[0].y = SPAWN_Y - 10;
  game.backEntities[1].x = SPAWN_X - 48;
  game.backEntities[1].y = SPAWN_Y + 10;

  squad.forEach(p => {
    p.hp = p.maxHp;
    p.mp = p.maxMp;
  });

  addLog(`[全滅懲罰] 出戰怪物（${squad.length} 隻）全數死亡！持有銀幣減半（損失 ${lostGold.toLocaleString()} 銀幣，剩餘 ${game.gold.toLocaleString()}），已傳送回重生點復活！`, 'log-boss');
  addFloatText(SPAWN_X, SPAWN_Y - 34, `💀 全滅！銀幣減半 (-${lostGold})`, '#ef4444');
}

function gainPetExp(pet, expAmount) {
  if (!pet || pet.hp <= 0 || pet.lv >= pet.maxLv) return;
  const sp = DQM_SPECIES[pet.species] || DQM_SPECIES['史萊姆'];
  pet.exp += expAmount;

  while (pet.exp >= pet.maxExp && pet.lv < pet.maxLv) {
    pet.exp -= pet.maxExp;
    pet.lv += 1;
    pet.maxExp = Math.round(pet.maxExp * 1.22);

    const plusBonus = 1 + pet.plus * 0.12;
    pet.maxHp = Math.min(999, pet.maxHp + Math.round(sp.growth.hp * plusBonus));
    pet.maxMp = Math.min(999, pet.maxMp + Math.round(sp.growth.mp * plusBonus));
    pet.atk = Math.min(999, pet.atk + Math.round(sp.growth.atk * plusBonus));
    pet.def = Math.min(999, pet.def + Math.round(sp.growth.def * plusBonus));
    pet.agl = Math.min(999, pet.agl + Math.round(sp.growth.agl * plusBonus));
    pet.int = Math.min(999, pet.int + Math.round(sp.growth.int * plusBonus));
    pet.hp = pet.maxHp;
    pet.mp = pet.maxMp;

    addLog(`[升等] ${pet.name} 升至 Lv.${pet.lv}！（攻${pet.atk}/守${pet.def}/敏${pet.agl}/賢${pet.int}）`, 'log-up');
    if (pet.lv === MIN_BREED_LV) {
      addLog(`[可配合] ${pet.name} 已達到 Lv.${MIN_BREED_LV}，符合配合神殿資格！`, 'log-dqm');
    }

    sp.learnset.forEach(entry => {
      if (pet.lv >= entry.lv && pet.int >= entry.reqInt && !pet.skills.includes(entry.skill)) {
        if (pet.skills.length < 8) {
          pet.skills.push(entry.skill);
          addLog(`[領悟特技] ${pet.name} 學會了「${entry.skill}」！`, 'log-dqm');
        }
      }
    });
  }
}

function handleMonsterKill(monster, killerPet) {
  const idx = game.monsters.indexOf(monster);
  if (idx !== -1) game.monsters.splice(idx, 1);

  game.gold += monster.gold;
  game.tamer.exp += monster.exp;
  addLog(`[戰報] ${killerPet.name} 打倒了 ${monster.name}（+${monster.exp} EXP，+${monster.gold} 銀幣）`, 'log-bat');

  if (monster.isBoss) {
    game.soul += 3;
    if (!game.hasGateKey) {
      game.hasGateKey = true;
      addLog(`[門主擊破] 獲得關鍵道具「下一關旅行之門鑰匙」（上限 1 把，不可疊加）與「特技思念 ×3」！`, 'log-dqm');
      addFloatText(monster.x, monster.y - 36, '🔑 獲得下一關鑰匙 (1/1)！', '#facc15');
    } else {
      addLog(`[門主擊破] 已持有「下一關旅行之門鑰匙」(1/1 上限不疊加)，本次額外獲得「特技思念 ×3」！`, 'log-sys');
      addFloatText(monster.x, monster.y - 36, '🔑 已持有鑰匙 (上限 1/1)', '#94a3b8');
    }
  } else if (Math.random() < 0.4) {
    game.soul += 1;
    addLog(`[掉落] 獲得「特技思念 ×1」（共 ${game.soul}）`, 'log-drop');
  }

  // 極低野生收服機率（無肉僅 0.4%）
  const sameSpeciesCount = game.pets.filter(p => p.species === monster.species).length;
  const crowdPenalty = Math.max(0.2, 1 - Math.max(0, sameSpeciesCount - 1) * 0.35);
  const baseRecruitRate = monster.isBoss ? 0.002 : (0.004 * crowdPenalty);
  const recruitChance = Math.min(0.75, baseRecruitRate + (monster.meatBonus || 0));

  if (game.pets.length < 15 && Math.random() < recruitChance) {
    const newPet = createDqmMonster(monster.species, 0);
    game.pets.push(newPet);

    if (game.backPetIds.length < 2) {
      game.backPetIds.push(newPet.id);
      const slotNum = game.backPetIds.length;
      const be = game.backEntities[slotNum - 1];
      if (be) { be.x = game.tamer.x - 20; be.y = game.tamer.y; }
      addLog(`[奇跡仲間] ${monster.name} 竟然加入成為夥伴！已自動編入「背後${slotNum}」隨行出戰！`, 'log-dqm');
    } else {
      addLog(`[奇跡仲間] ${monster.name} 爬起來看著你，想要加入成為夥伴！（牧場共 ${game.pets.length} 隻）`, 'log-dqm');
    }
    addFloatText(monster.x, monster.y - 25, '奇跡仲間加入！', '#facc15');
  }

  while (game.tamer.exp >= game.tamer.maxExp) {
    game.tamer.exp -= game.tamer.maxExp;
    game.tamer.lv += 1;
    game.tamer.maxExp = Math.round(game.tamer.maxExp * 1.25);
    addLog(`[大師升等] 怪物大師升至 Lv.${game.tamer.lv}！`, 'log-up');
  }

  gainPetExp(getMainPet(), monster.exp);
  getBackPets().forEach(bp => gainPetExp(bp, Math.round(monster.exp * 0.8)));

  spawnMonsters();
}

function findNearestMonster(fromX, fromY) {
  let best = null, bestDist = Infinity;
  for (const m of game.monsters) {
    if (m.hp <= 0) continue;
    const d = Math.hypot(m.x - fromX, m.y - fromY);
    if (d < bestDist) { bestDist = d; best = m; }
  }
  return { monster: best, dist: bestDist };
}

function setAfkState(state, silent = false) {
  if (game.afk === state) return;
  game.afk = state;
  const btn = document.getElementById('btnAfk');
  btn.textContent = game.afk ? '● 掛機中 (AFK)' : '○ 手動操作中';
  btn.classList.toggle('off', !game.afk);
  if (!silent) {
    addLog(game.afk ? '[掛機] 已開啟自動巡邏打怪！' : '[手動] 已切換為自由移動（按方向鍵/WASD或點擊地面）。', 'log-sys');
  }
}

function update(dt) {
  const tamer = game.tamer;
  const mainPet = getMainPet();
  const backPets = getBackPets();

  [mainPet, ...backPets].forEach(p => {
    if (p && p.hp > 0) p.mp = Math.min(p.maxMp, p.mp + 1.2 * dt);
  });

  const { monster: target } = findNearestMonster(tamer.x, tamer.y);

  let moveX = 0, moveY = 0;
  if (game.keys['ArrowUp'] || game.keys['KeyW']) moveY -= 1;
  if (game.keys['ArrowDown'] || game.keys['KeyS']) moveY += 1;
  if (game.keys['ArrowLeft'] || game.keys['KeyA']) moveX -= 1;
  if (game.keys['ArrowRight'] || game.keys['KeyD']) moveX += 1;

  if (moveX !== 0 || moveY !== 0) {
    game.clickTarget = null;
    if (game.afk) setAfkState(false, false);
    const len = Math.hypot(moveX, moveY);
    tamer.x += (moveX / len) * tamer.speed * dt;
    tamer.y += (moveY / len) * tamer.speed * dt;
  } else if (game.clickTarget) {
    const dx = game.clickTarget.x - tamer.x;
    const dy = game.clickTarget.y - tamer.y;
    const dist = Math.hypot(dx, dy);
    if (dist > 6) {
      tamer.x += (dx / dist) * Math.min(dist, tamer.speed * dt);
      tamer.y += (dy / dist) * Math.min(dist, tamer.speed * dt);
    } else {
      game.clickTarget = null;
    }
  } else if (game.afk && target) {
    const dx = target.x - tamer.x;
    const dy = target.y - tamer.y;
    const dist = Math.hypot(dx, dy);
    if (dist > 95) {
      tamer.x += (dx / dist) * tamer.speed * dt;
      tamer.y += (dy / dist) * tamer.speed * dt;
    }
  }

  tamer.x = Math.max(40, Math.min(WORLD_W - 40, tamer.x));
  tamer.y = Math.max(40, Math.min(WORLD_H - 40, tamer.y));

  const lastTrail = game.tamerTrail[0];
  if (!lastTrail || Math.hypot(tamer.x - lastTrail.x, tamer.y - lastTrail.y) > 4) {
    game.tamerTrail.unshift({ x: tamer.x, y: tamer.y });
    if (game.tamerTrail.length > 45) game.tamerTrail.pop();
  }

  const me = game.mainEntity;
  me.cd = Math.max(0, me.cd - dt);
  me.healCd = Math.max(0, me.healCd - dt);

  if (mainPet.hp > 0 && target && Math.hypot(target.x - tamer.x, target.y - tamer.y) < 380) {
    const goalX = target.x - 24;
    const goalY = target.y;
    const dx = goalX - me.x;
    const dy = goalY - me.y;
    const dist = Math.hypot(dx, dy);
    if (dist > 4) {
      me.x += (dx / dist) * Math.min(dist, 235 * dt);
      me.y += (dy / dist) * Math.min(dist, 235 * dt);
    }

    const healSkill = mainPet.skills.find(s => SKILL_DB[s]?.type === 'heal');
    if (game.tactic === 'heal' && healSkill && me.healCd <= 0) {
      const injured = [mainPet, ...backPets].find(p => p && p.hp > 0 && p.hp < p.maxHp * 0.6);
      const mpCost = SKILL_DB[healSkill].mp;
      if (injured && mainPet.mp >= mpCost) {
        me.healCd = 2.2;
        mainPet.mp -= mpCost;
        const healVal = calcDqmDamage(mainPet, 0, healSkill);
        injured.hp = Math.min(injured.maxHp, injured.hp + healVal);
        addFloatText(tamer.x, tamer.y - 26, `${healSkill} +${healVal}`, '#4ade80');
        addLog(`[咒文] ${mainPet.name} 詠唱 ${healSkill}，${injured.name} 恢復 ${healVal} HP！`, 'log-heal');
      }
    }

    if (dist < 42 && me.cd <= 0 && target.hp > 0) {
      me.cd = Math.max(0.55, 1.25 - mainPet.agl * 0.002);
      const atkSkills = mainPet.skills.filter(s => SKILL_DB[s] && SKILL_DB[s].type !== 'heal');
      const usableSkills = atkSkills.filter(s => mainPet.mp >= (SKILL_DB[s].mp || 0));
      const chosenSkill = (usableSkills.length > 0 && (game.tactic === 'attack' || Math.random() < 0.7))
        ? usableSkills[usableSkills.length - 1]
        : null;

      if (chosenSkill) mainPet.mp -= (SKILL_DB[chosenSkill].mp || 0);
      const dmg = calcDqmDamage(mainPet, target.def, chosenSkill);
      target.hp -= dmg;
      addFloatText(target.x - 14, target.y - 18, chosenSkill ? `${chosenSkill} -${dmg}` : `-${dmg}`, chosenSkill ? SKILL_DB[chosenSkill].color : '#fff');
      if (target.hp <= 0) handleMonsterKill(target, mainPet);
    }
  } else {
    me.x += (tamer.x + 34 - me.x) * Math.min(1, 7 * dt);
    me.y += (tamer.y + 4 - me.y) * Math.min(1, 7 * dt);
  }

  backPets.forEach((pet, idx) => {
    const be = game.backEntities[idx];
    if (!be) return;
    be.cd = Math.max(0, be.cd - dt);

    const alive = pet.hp > 0;
    const combatTarget = (alive && target && target.hp > 0 && Math.hypot(target.x - tamer.x, target.y - tamer.y) < 340) ? target : null;

    let goalX, goalY;
    if (combatTarget) {
      goalX = combatTarget.x + (idx === 0 ? -12 : 12);
      goalY = combatTarget.y + (idx === 0 ? -26 : 26);
    } else {
      const trailIdx = Math.min(game.tamerTrail.length - 1, (idx + 1) * 10);
      const pos = game.tamerTrail[trailIdx];
      goalX = pos ? pos.x - 8 : tamer.x - (idx + 1) * 28;
      goalY = pos ? pos.y + (idx === 0 ? -10 : 10) : tamer.y + (idx === 0 ? -10 : 10);
    }

    const dx = goalX - be.x;
    const dy = goalY - be.y;
    const dist = Math.hypot(dx, dy);
    const spd = combatTarget ? 225 : 195;
    if (dist > 3) {
      be.x += (dx / dist) * Math.min(dist, spd * dt);
      be.y += (dy / dist) * Math.min(dist, spd * dt);
    }

    if (alive && combatTarget && dist < 44 && be.cd <= 0) {
      be.cd = Math.max(0.65, 1.4 - pet.agl * 0.002 + idx * 0.2);

      const bHeal = pet.skills.find(s => SKILL_DB[s]?.type === 'heal');
      const injured = [mainPet, ...backPets].find(p => p && p.hp > 0 && p.hp < p.maxHp * 0.55);
      if (game.tactic === 'heal' && bHeal && injured && pet.mp >= SKILL_DB[bHeal].mp) {
        pet.mp -= SKILL_DB[bHeal].mp;
        const hVal = calcDqmDamage(pet, 0, bHeal);
        injured.hp = Math.min(injured.maxHp, injured.hp + hVal);
        addFloatText(be.x, be.y - 20, `${bHeal} +${hVal}`, '#4ade80');
        return;
      }

      const atkSkills = pet.skills.filter(s => SKILL_DB[s] && SKILL_DB[s].type !== 'heal' && pet.mp >= (SKILL_DB[s].mp || 0));
      const chosen = (atkSkills.length > 0 && Math.random() < 0.65) ? atkSkills[atkSkills.length - 1] : null;
      if (chosen) pet.mp -= (SKILL_DB[chosen].mp || 0);
      const dmg = calcDqmDamage(pet, combatTarget.def, chosen);
      combatTarget.hp -= dmg;
      addFloatText(combatTarget.x + (idx === 0 ? -24 : 20), combatTarget.y - 30 - idx * 14, chosen ? `${chosen} -${dmg}` : `-${dmg}`, '#7dd3fc');
      if (combatTarget.hp <= 0) handleMonsterKill(combatTarget, pet);
    }
  });

  game.monsters.forEach(m => {
    if (m.hp <= 0) return;
    m.atkCd = Math.max(0, m.atkCd - dt);

    const aliveSquad = [
      { pet: mainPet, ent: me },
      ...backPets.map((bp, i) => ({ pet: bp, ent: game.backEntities[i] }))
    ].filter(u => u.pet && u.pet.hp > 0 && u.ent);

    if (aliveSquad.length === 0) return;

    let nearestUnit = aliveSquad[0];
    let minUnitDist = Math.hypot(m.x - nearestUnit.ent.x, m.y - nearestUnit.ent.y);
    for (let i = 1; i < aliveSquad.length; i++) {
      const d = Math.hypot(m.x - aliveSquad[i].ent.x, m.y - aliveSquad[i].ent.y);
      if (d < minUnitDist) { minUnitDist = d; nearestUnit = aliveSquad[i]; }
    }

    if (m.isBoss) {
      m.healCd = Math.max(0, (m.healCd || 0) - dt);
      m.aoeCd = Math.max(0, (m.aoeCd || 0) - dt);

      if (m.hp < m.maxHp * 0.85 && m.healCd <= 0 && minUnitDist < 260) {
        m.healCd = 4.2;
        const healAmt = 140 + Math.floor(Math.random() * 45);
        m.hp = Math.min(m.maxHp, m.hp + healAmt);
        addFloatText(m.x, m.y - 28, `貝霍伊馬 +${healAmt}`, '#4ade80');
        addLog(`[門主特技] ${m.name} 詠唱「貝霍伊馬」，回復了 ${healAmt} HP！`, 'log-boss');
      }

      if (minUnitDist < 155 && m.aoeCd <= 0) {
        m.aoeCd = 3.8;
        const aoeRadius = 175;
        addAoeRing(m.x, m.y, aoeRadius, '#facc15');
        addLog(`[門主範圍技] ${m.name} 施放全範圍「王之伊奧拉」，震傷周圍所有夥伴！`, 'log-boss');

        aliveSquad.forEach(u => {
          if (Math.hypot(u.ent.x - m.x, u.ent.y - m.y) <= aoeRadius) {
            const aoeDmg = Math.max(12, Math.round((46 + Math.random() * 14) - u.pet.def * 0.25));
            applyPetDamage(u.pet, u.ent, aoeDmg, '範圍 -', '#facc15');
          }
        });
      }

      if (minUnitDist < 70 && m.atkCd <= 0 && nearestUnit.pet.hp > 0) {
        m.atkCd = 1.6;
        const dmg = calcDqmDamage(m, nearestUnit.pet.def, null);
        applyPetDamage(nearestUnit.pet, nearestUnit.ent, dmg, '-', '#f87171');
      }
    } else {
      if (minUnitDist < 60 && m.atkCd <= 0 && nearestUnit.pet.hp > 0) {
        m.atkCd = 1.65;
        const dmg = calcDqmDamage(m, nearestUnit.pet.def, null);
        applyPetDamage(nearestUnit.pet, nearestUnit.ent, dmg, '-', '#f87171');
      }
    }
  });

  for (let i = game.aoeRings.length - 1; i >= 0; i--) {
    game.aoeRings[i].life -= dt;
    if (game.aoeRings[i].life <= 0) game.aoeRings.splice(i, 1);
  }

  for (let i = game.floatingTexts.length - 1; i >= 0; i--) {
    const ft = game.floatingTexts[i];
    ft.y -= 28 * dt;
    ft.life -= dt;
    if (ft.life <= 0) game.floatingTexts.splice(i, 1);
  }
}

function render() {
  const tamer = game.tamer;
  const camX = tamer.x - canvas.width * 0.48;
  const camY = tamer.y - canvas.height * 0.48;

  ctx.fillStyle = '#182b20';
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  ctx.save();
  ctx.translate(-camX, -camY);

  ctx.fillStyle = '#222b33';
  ctx.fillRect(0, 0, TOWN_BOUND_X, WORLD_H);
  ctx.strokeStyle = '#334155';
  ctx.lineWidth = 3;
  ctx.beginPath();
  ctx.moveTo(TOWN_BOUND_X, 0);
  ctx.lineTo(TOWN_BOUND_X, WORLD_H);
  ctx.stroke();

  ctx.strokeStyle = '#4ade80';
  ctx.lineWidth = 2;
  ctx.beginPath();
  ctx.arc(SPAWN_X, SPAWN_Y, 34, 0, Math.PI * 2);
  ctx.stroke();
  ctx.fillStyle = '#86efac';
  ctx.font = 'bold 12px sans-serif';
  ctx.textAlign = 'center';
  ctx.fillText('✦ 重生點・神父祭壇 ✦', SPAWN_X, SPAWN_Y - 42);

  ctx.textAlign = 'left';
  ctx.fillStyle = '#94a3b8';
  ctx.font = 'bold 16px sans-serif';
  ctx.fillText('勇者鬥惡龍怪物仙境・大樹之國 ✦', 120, 260);
  ctx.fillStyle = '#facc15';
  ctx.font = 'bold 14px sans-serif';
  ctx.fillText('➔ 九大族系棲地收服夥伴，練到 Lv.20 後用族系配合培育強種挑戰【門主】！（全滅銀幣減半）', 140, 460);

  ctx.fillStyle = '#223d2d';
  for (let gx = 480; gx < WORLD_W; gx += 140) {
    for (let gy = 90; gy < WORLD_H; gy += 130) {
      ctx.fillRect(gx, gy, 8, 4);
      ctx.fillRect(gx + 12, gy + 6, 6, 4);
    }
  }

  ctx.textAlign = 'center';
  ctx.font = 'bold 13px sans-serif';
  FAMILY_LIST.forEach((f, i) => {
    const zx = 520 + ((WORLD_W - 620) / 9) * (i + 0.5);
    ctx.fillStyle = 'rgba(148,163,184,0.55)';
    ctx.fillText(`${f} 棲地`, zx, 96);
  });

  if (game.clickTarget) {
    ctx.strokeStyle = '#38bdf8';
    ctx.lineWidth = 2;
    ctx.beginPath();
    ctx.arc(game.clickTarget.x, game.clickTarget.y, 10, 0, Math.PI * 2);
    ctx.stroke();
  }

  game.aoeRings.forEach(r => {
    const progress = 1 - (r.life / r.maxLife);
    ctx.save();
    ctx.strokeStyle = r.color;
    ctx.globalAlpha = Math.max(0, r.life / r.maxLife);
    ctx.lineWidth = 4;
    ctx.beginPath();
    ctx.arc(r.x, r.y, r.radius * (0.3 + 0.7 * progress), 0, Math.PI * 2);
    ctx.stroke();
    ctx.restore();
  });

  game.monsters.forEach(m => {
    const s = m.size;
    ctx.fillStyle = m.color;
    ctx.fillRect(m.x - s / 2, m.y - s / 2, s, s);
    if (m.isBoss) {
      ctx.fillStyle = '#facc15';
      ctx.fillRect(m.x - 10, m.y - s / 2 - 5, 20, 5);
    }
    ctx.fillStyle = '#0f172a';
    ctx.fillRect(m.x - 5, m.y - 3, 3, 4);
    ctx.fillRect(m.x + 2, m.y - 3, 3, 4);
    ctx.font = 'bold 11px sans-serif';
    ctx.textAlign = 'center';
    ctx.fillStyle = m.isBoss ? '#facc15' : '#e2e8f0';
    const meatTag = m.meatBonus > 0 ? ' 🍖' : '';
    ctx.fillText(`Lv.${m.lv} ${m.name}${meatTag}`, m.x, m.y - s / 2 - 14);

    const bw = m.isBoss ? 54 : 34;
    ctx.fillStyle = '#0f172a';
    ctx.fillRect(m.x - bw / 2, m.y - s / 2 - 9, bw, 4);
    ctx.fillStyle = '#ef4444';
    ctx.fillRect(m.x - bw / 2, m.y - s / 2 - 9, bw * Math.max(0, m.hp / m.maxHp), 4);
  });

  const backPets = getBackPets();
  backPets.forEach((pet, idx) => {
    const be = game.backEntities[idx];
    if (!be) return;
    const isDead = pet.hp <= 0;
    ctx.save();
    if (isDead) ctx.globalAlpha = 0.4;
    ctx.fillStyle = isDead ? '#64748b' : pet.color;
    ctx.fillRect(be.x - 9, be.y - 9, 18, 18);
    ctx.strokeStyle = isDead ? '#ef4444' : '#93c5fd';
    ctx.lineWidth = 1.5;
    ctx.strokeRect(be.x - 9, be.y - 9, 18, 18);

    ctx.fillStyle = pet.eye || '#fff';
    ctx.fillRect(be.x - 3, be.y - 3, 2, 3);
    ctx.fillRect(be.x + 2, be.y - 3, 2, 3);

    ctx.font = 'bold 10.5px sans-serif';
    ctx.textAlign = 'center';
    ctx.fillStyle = isDead ? '#fca5a5' : '#bae6fd';
    ctx.fillText(isDead ? `${pet.name} (陣亡)` : `${pet.name} Lv.${pet.lv}`, be.x, be.y - 18);

    const bw = 26;
    ctx.fillStyle = '#0f172a';
    ctx.fillRect(be.x - bw / 2, be.y - 14, bw, 3.5);
    ctx.fillStyle = '#22c55e';
    ctx.fillRect(be.x - bw / 2, be.y - 14, bw * Math.max(0, pet.hp / pet.maxHp), 3.5);
    ctx.restore();
  });

  ctx.fillStyle = '#3b82f6';
  ctx.fillRect(tamer.x - 10, tamer.y - 12, 20, 24);
  ctx.fillStyle = '#fde047';
  ctx.fillRect(tamer.x - 10, tamer.y - 15, 20, 6);
  ctx.font = 'bold 12px sans-serif';
  ctx.textAlign = 'center';
  ctx.fillStyle = '#ffffff';
  ctx.fillText(`Lv.${tamer.lv} 怪物大師`, tamer.x, tamer.y - 21);

  const mainPet = getMainPet();
  const me = game.mainEntity;
  const mainDead = mainPet.hp <= 0;
  ctx.save();
  if (mainDead) ctx.globalAlpha = 0.4;
  ctx.fillStyle = mainDead ? '#64748b' : mainPet.color;
  ctx.fillRect(me.x - 11, me.y - 11, 22, 22);
  ctx.strokeStyle = mainDead ? '#ef4444' : '#fde047';
  ctx.lineWidth = 1.5;
  ctx.strokeRect(me.x - 11, me.y - 11, 22, 22);
  ctx.fillStyle = '#ffffff';
  ctx.fillRect(me.x + 2, me.y - 4, 3, 4);
  ctx.font = 'bold 11px sans-serif';
  ctx.textAlign = 'center';
  ctx.fillStyle = mainDead ? '#fca5a5' : '#fed7aa';
  ctx.fillText(mainDead ? `${mainPet.name} (陣亡)` : `${mainPet.name} Lv.${mainPet.lv}`, me.x, me.y - 20);

  const mbw = 30;
  ctx.fillStyle = '#0f172a';
  ctx.fillRect(me.x - mbw / 2, me.y - 16, mbw, 4);
  ctx.fillStyle = '#22c55e';
  ctx.fillRect(me.x - mbw / 2, me.y - 16, mbw * Math.max(0, mainPet.hp / mainPet.maxHp), 4);
  ctx.restore();

  game.floatingTexts.forEach(ft => {
    ctx.font = 'bold 12px sans-serif';
    ctx.textAlign = 'center';
    ctx.fillStyle = ft.color;
    ctx.fillText(ft.text, ft.x, ft.y);
  });

  ctx.restore();

  miniCtx.fillStyle = '#18241e';
  miniCtx.fillRect(0, 0, miniCanvas.width, miniCanvas.height);
  const sx = miniCanvas.width / WORLD_W;
  const sy = miniCanvas.height / WORLD_H;

  game.monsters.forEach(m => {
    miniCtx.fillStyle = m.isBoss ? '#facc15' : '#ef4444';
    const dot = m.isBoss ? 5 : 3;
    miniCtx.fillRect(m.x * sx - dot / 2, m.y * sy - dot / 2, dot, dot);
  });
  miniCtx.fillStyle = '#38bdf8';
  miniCtx.fillRect(tamer.x * sx - 2, tamer.y * sy - 2, 4, 4);
  miniCtx.fillStyle = '#f97316';
  miniCtx.fillRect(me.x * sx - 1.5, me.y * sy - 1.5, 3, 3);
  backPets.forEach((_, idx) => {
    const be = game.backEntities[idx];
    if (!be) return;
    miniCtx.fillStyle = '#4ade80';
    miniCtx.fillRect(be.x * sx - 1.5, be.y * sy - 1.5, 3, 3);
  });

  updateHUD();
}

function updateHUD() {
  const t = game.tamer;
  const mp = getMainPet();
  const bp = getBackPets();

  document.getElementById('uiTamerLv').textContent = `Lv.${t.lv}`;
  document.getElementById('uiMainPetInfo').innerHTML =
    `主戰：<strong style="color:${mp.color}">${mp.name}</strong>【${mp.family}】+${mp.plus} Lv.${mp.lv}/${mp.maxLv}${mp.hp <= 0 ? ' <span style="color:#f87171;">[陣亡]</span>' : ''}`;

  document.getElementById('stAtk').textContent = mp.atk;
  document.getElementById('stDef').textContent = mp.def;
  document.getElementById('stAgl').textContent = mp.agl;
  document.getElementById('stInt').textContent = mp.int;

  document.getElementById('uiSkillTags').innerHTML =
    mp.skills.map(s => `<span class="skill-tag">${s}</span>`).join('');

  const atkSk = mp.skills.find(s => SKILL_DB[s]?.type !== 'heal') || '—';
  const healSk = mp.skills.find(s => SKILL_DB[s]?.type === 'heal') || '—';
  document.getElementById('slot0').textContent = atkSk;
  document.getElementById('slot1').textContent = healSk;

  document.getElementById('uiHpBar').style.width = `${(mp.hp / mp.maxHp) * 100}%`;
  document.getElementById('uiHpText').textContent = `HP ${Math.floor(mp.hp)} / ${mp.maxHp}`;
  document.getElementById('uiMpBar').style.width = `${(mp.mp / mp.maxMp) * 100}%`;
  document.getElementById('uiMpText').textContent = `MP ${Math.floor(mp.mp)} / ${mp.maxMp}`;

  document.getElementById('uiGold').textContent = game.gold.toLocaleString();
  document.getElementById('uiMeat1').textContent = game.meat1;
  document.getElementById('uiMeat2').textContent = game.meat2;
  document.getElementById('uiLeaf').textContent = game.leaf;
  document.getElementById('uiSoul').textContent = game.soul;
  const keyEl = document.getElementById('uiKeys');
  keyEl.textContent = `${game.hasGateKey ? 1 : 0}/${MAX_STAGE_KEYS}`;
  keyEl.style.color = game.hasGateKey ? '#4ade80' : '#38bdf8';
  document.getElementById('uiCoords').textContent = `(${Math.round(t.x)}, ${Math.round(t.y)})`;

  document.getElementById('uiExpBar').style.width = `${(t.exp / t.maxExp) * 100}%`;
  document.getElementById('uiExpText').textContent = `EXP ${t.exp} / ${t.maxExp}`;

  const renderSquadRow = (p, roleClass, roleLabel) => {
    const dead = p.hp <= 0;
    const tag = dead ? `<span class="role-tag role-dead">陣亡</span>` : `<span class="role-tag ${roleClass}">${roleLabel}</span>`;
    return `<div class="squad-item ${dead ? 'dead' : ''}"><span>${tag}${p.name} +${p.plus} Lv.${p.lv}</span><span>HP${Math.floor(p.hp)}/${p.maxHp}</span></div>`;
  };

  const rows = [renderSquadRow(mp, 'role-main', '主戰')];
  for (let i = 0; i < 2; i++) {
    if (bp[i]) {
      rows.push(renderSquadRow(bp[i], 'role-back', `背後${i + 1}`));
    } else {
      rows.push(`<div class="squad-item empty"><span><span class="role-tag role-empty">背後${i + 1}</span>（空位・待收服夥伴）</span><span>—</span></div>`);
    }
  }
  document.getElementById('uiSquadMini').innerHTML = rows.join('');
}

function throwMeat(tier) {
  const { monster } = findNearestMonster(game.tamer.x, game.tamer.y);
  if (!monster) { addLog('[提示] 附近沒有野生怪物可以丟肉！', 'log-sys'); return; }
  if (tier === 1) {
    if (game.meat1 <= 0) { addLog('[提示] 燻肉已用完，請到道具商店購買！', 'log-sys'); return; }
    game.meat1 -= 1;
    monster.meatBonus = Math.min(0.65, (monster.meatBonus || 0) + 0.15);
    addLog(`[丟肉] 丟出「燻肉」！${monster.name} 吃得很開心（收服率 +15%）！`, 'log-dqm');
    addFloatText(monster.x, monster.y - 26, '🍖 友好度UP!', '#fb923c');
  } else {
    if (game.meat2 <= 0) { addLog('[提示] 霜降肉已用完，請到道具商店購買！', 'log-sys'); return; }
    game.meat2 -= 1;
    monster.meatBonus = Math.min(0.75, (monster.meatBonus || 0) + 0.45);
    addLog(`[丟肉] 丟出頂級「霜降肉」！${monster.name} 眼神發亮（收服率 +45%）！`, 'log-dqm');
    addFloatText(monster.x, monster.y - 26, '🥩 超友好！', '#f472b6');
  }
}

function toggleAfk() { setAfkState(!game.afk, false); }

function toggleTactic() {
  game.tactic = game.tactic === 'heal' ? 'attack' : 'heal';
  const label = game.tactic === 'heal' ? '珍惜生命' : '全力進攻';
  document.getElementById('uiTactic').textContent = label;
  addLog(`[作戰指令] 已切換為「${label}」！`, 'log-sys');
}

function healFull() {
  [getMainPet(), ...getBackPets()].forEach(p => {
    if (!p) return;
    p.hp = p.maxHp;
    p.mp = p.maxMp;
  });
  addLog('[神父] 出戰怪物的 HP 與 MP 已完全回復（含復活陣亡夥伴）！', 'log-heal');
}

function manualCast(slotIdx) {
  const mp = getMainPet();
  if (!mp || mp.hp <= 0) { addLog('[提示] 主戰怪物已戰鬥不能，無法施放咒文！', 'log-sys'); return; }
  if (slotIdx === 1) {
    const healSk = mp.skills.find(s => SKILL_DB[s]?.type === 'heal');
    if (!healSk || mp.mp < SKILL_DB[healSk].mp) return;
    mp.mp -= SKILL_DB[healSk].mp;
    const hVal = calcDqmDamage(mp, 0, healSk);
    mp.hp = Math.min(mp.maxHp, mp.hp + hVal);
    addFloatText(game.mainEntity.x, game.mainEntity.y - 24, `${healSk} +${hVal}`, '#4ade80');
  } else {
    const atkSk = mp.skills.find(s => SKILL_DB[s]?.type !== 'heal');
    const { monster } = findNearestMonster(game.mainEntity.x, game.mainEntity.y);
    if (!atkSk || !monster || mp.mp < (SKILL_DB[atkSk].mp || 0)) return;
    mp.mp -= (SKILL_DB[atkSk].mp || 0);
    const dmg = calcDqmDamage(mp, monster.def, atkSk);
    monster.hp -= dmg;
    addFloatText(monster.x, monster.y - 20, `${atkSk} -${dmg}`, '#fb923c');
    if (monster.hp <= 0) handleMonsterKill(monster, mp);
  }
}

function refreshShopModalUI() {
  document.getElementById('shopGold').textContent = game.gold.toLocaleString();
  document.getElementById('shopSoul').textContent = game.soul;
  document.getElementById('shopLeaf').textContent = game.leaf;
}

function buyItem(item, cost) {
  if (game.gold < cost) { alert('銀幣不足！'); return; }
  game.gold -= cost;
  if (item === 'meat1') {
    game.meat1 += 1;
    addLog('[商店] 購買了「燻肉」×1！', 'log-sys');
  } else if (item === 'meat2') {
    game.meat2 += 1;
    addLog('[商店] 購買了「霜降肉」×1！', 'log-sys');
  } else if (item === 'leaf') {
    game.leaf += 1;
    addLog(`[商店] 購買了「世界樹葉（復活葉）」×1（目前持有 ${game.leaf} 片）！`, 'log-heal');
  }
  refreshShopModalUI();
}

// ==================== 購買能力種子（消耗 10 個特技思念） ====================
function buySeed(statType) {
  const SEED_COST = 10;
  if (game.soul < SEED_COST) {
    alert(`特技思念不足 ${SEED_COST} 個！（目前持有 ${game.soul} 個）`);
    return;
  }

  const mp = getMainPet();
  if (!mp) return;

  game.soul -= SEED_COST;
  let seedName = '';
  let effectDesc = '';

  if (statType === 'atk') {
    mp.atk = Math.min(999, mp.atk + 1);
    seedName = '力量種子';
    effectDesc = `ATK +1（目前 ${mp.atk}）`;
  } else if (statType === 'def') {
    mp.def = Math.min(999, mp.def + 1);
    seedName = '守護種子';
    effectDesc = `DEF +1（目前 ${mp.def}）`;
  } else if (statType === 'int') {
    mp.int = Math.min(999, mp.int + 1);
    seedName = '聰明種子';
    effectDesc = `INT +1（目前 ${mp.int}）`;
  } else if (statType === 'hp') {
    mp.maxHp = Math.min(999, mp.maxHp + 5);
    if (mp.hp > 0) mp.hp = Math.min(mp.maxHp, mp.hp + 5);
    seedName = '生命種子';
    effectDesc = `最大 HP +5（目前 ${mp.maxHp}）`;
  } else if (statType === 'mp') {
    mp.maxMp = Math.min(999, mp.maxMp + 5);
    mp.mp = Math.min(mp.maxMp, mp.mp + 5);
    seedName = '魔力種子';
    effectDesc = `最大 MP +5（目前 ${mp.maxMp}）`;
  }

  refreshShopModalUI();
  addFloatText(game.mainEntity.x, game.mainEntity.y - 26, `🌱 ${seedName}！`, '#c084fc');
  addLog(`[能力種子] 消耗 10 個特技思念購買「${seedName}」，主戰「${mp.name}」永久 ${effectDesc}！`, 'log-drop');
}

function openModal(id) {
  document.getElementById(id).style.display = 'flex';
  if (id === 'petModal') renderPetModal();
  if (id === 'shopModal') refreshShopModalUI();
  if (id === 'guideModal') renderGuide();
}

function renderGuide() {
  const el = document.getElementById('guideContent');
  const chainRows = FAMILY_LIST.map(f => {
    const c = FAMILY_CHAIN[f];
    return `<tr><td style="color:${FAMILY_DB[f].color};font-weight:bold;">${f}</td><td>${c[0].name}</td><td>${c[1].name} <span style="color:#facc15;">(+${c[1].req} 以上)</span></td><td>${c[2].name} <span style="color:#facc15;">(+${c[2].req} 以上)</span></td></tr>`;
  }).join('');
  const crossRows = Object.entries(CROSS_TABLE).map(([k, v]) => {
    const [a, b] = k.split('|');
    return `<tr><td>${a}</td><td>${b}</td><td style="color:${v[1]};font-weight:bold;">${v[0]}</td><td style="color:#fbbf24;">${v[0]}·改</td></tr>`;
  }).join('');
  const specialRows = Object.entries(SPECIAL_BREEDS).map(([k, v]) => {
    const [a, b] = k.split('|');
    return `<tr><td style="color:#fde047;">${a}</td><td style="color:#fde047;">${b}</td><td style="color:#f472b6;font-weight:bold;">${v}</td></tr>`;
  }).join('');
  el.innerHTML = `
    <div class="breed-box">
      <strong style="color:#4ade80;">📐 配合基本規則（系統致敬 GBC 版怪物仙境・名稱皆為原創）</strong>
      <div style="margin-top:6px;">
        ① 子代 <strong>＋值 ＝ 血統＋值 ＋ 對象＋值 ＋ 1</strong>。＋值越高成長越快，等級上限＝Lv.20＋＋值×5。<br>
        ② <strong>同族配合</strong>：誕生同族更高階的進化種；子代＋值未達門檻時誕生基礎種 → 先重複配合「養＋值」再衝階。<br>
        ③ <strong>跨族配合</strong>：誕生該族系組合專屬的合成種（下表）；子代＋值達 <strong>+4 以上</strong>誕生強化種「·改」。<br>
        ④ 特技由雙親共同繼承（最多 8 個）；初期數值繼承雙親各 1/4。陣亡與否不影響配合。<br>
        ⑤ 兩隻指定的最終種配合可觸發<strong>特殊配合</strong>，誕生傳說級「？？？系」。
      </div>
    </div>
    <div class="shop-section-label">🧬 同族進化鏈（配合同族怪物誕生）</div>
    <table style="width:100%; border-collapse:collapse; font-size:11.5px;">
      <tr style="color:#94a3b8;"><td>族系</td><td>基礎種</td><td>進化種</td><td>最終種</td></tr>
      ${chainRows}
    </table>
    <div class="shop-section-label">⚔️ 跨族合成種全表（+4 以上誕生「·改」強化種）</div>
    <table style="width:100%; border-collapse:collapse; font-size:11.5px;">
      <tr style="color:#94a3b8;"><td>族系 A</td><td>族系 B</td><td>誕生合成種</td><td>+4 強化種</td></tr>
      ${crossRows}
    </table>
    <div class="shop-section-label">🌟 特殊配合（傳說級 ？？？系）</div>
    <table style="width:100%; border-collapse:collapse; font-size:11.5px;">
      <tr style="color:#94a3b8;"><td>血統</td><td>對象</td><td>誕生</td></tr>
      ${specialRows}
    </table>
  `;
}
function closeModal(id) {
  document.getElementById(id).style.display = 'none';
  canvas.focus();
}

function setMainPet(id) {
  if (game.mainPetId === id) return;
  const backIdx = game.backPetIds.indexOf(id);
  if (backIdx !== -1) game.backPetIds[backIdx] = game.mainPetId;
  game.mainPetId = id;
  renderPetModal();
  addLog(`[編隊] 已更換主戰前鋒為「${getMainPet().name}」！`, 'log-sys');
}

function setBackSlot(slotIndex, id) {
  if (game.mainPetId === id) return;
  if (game.backPetIds.length === 0) {
    game.backPetIds.push(id);
    renderPetModal();
    addLog(`[編隊] 已將夥伴編入背後隨行位置！`, 'log-sys');
    return;
  }
  const otherIdx = slotIndex === 0 ? 1 : 0;
  if (game.backPetIds[otherIdx] === id) {
    if (game.backPetIds[slotIndex] !== undefined) {
      game.backPetIds[otherIdx] = game.backPetIds[slotIndex];
    } else {
      game.backPetIds.splice(otherIdx, 1);
    }
  }
  game.backPetIds[slotIndex] = id;
  game.backPetIds = game.backPetIds.filter(Boolean);
  renderPetModal();
  addLog(`[編隊] 已更新背後隨行怪物配置！`, 'log-sys');
}

function reviveInModal(petId) {
  if (useReviveLeaf(petId)) {
    renderPetModal();
  }
}

function renderPetModal() {
  const listEl = document.getElementById('petListContainer');
  listEl.innerHTML = game.pets.map(p => {
    const isMain = p.id === game.mainPetId;
    const backIdx = game.backPetIds.indexOf(p.id);
    const isDead = p.hp <= 0;
    const lvBadge = p.lv >= MIN_BREED_LV
      ? `<span class="lv-ready-badge">可配合</span>`
      : `<span class="lv-lock-badge">需 Lv.${MIN_BREED_LV}</span>`;
    const deadBadge = isDead ? `<span class="lv-lock-badge">💀 陣亡</span>` : '';
    const reviveBtn = isDead
      ? `<button class="btn-sm btn-revive" onclick="reviveInModal(${p.id})">🌿 復活葉(${game.leaf})</button>`
      : '';
    return `
      <div class="pet-card">
        <div>
          <strong style="color:${p.color}">${p.name}</strong>【${p.family}】+${p.plus} Lv.${p.lv}/${p.maxLv}${lvBadge}${deadBadge}
          <div style="font-size:11px; color:#cbd5e1;">HP${Math.floor(p.hp)}/${p.maxHp} MP${Math.floor(p.mp)}/${p.maxMp} ｜ 攻${p.atk} 守${p.def} 敏${p.agl} 賢${p.int}</div>
          <div style="font-size:10.5px; color:#94a3b8;">特技(${p.skills.length}/8)：${p.skills.join('、')}</div>
        </div>
        <div class="pet-card-actions">
          ${reviveBtn}
          <button class="btn-sm ${isMain ? 'active-main' : ''}" onclick="setMainPet(${p.id})">主戰</button>
          <button class="btn-sm ${backIdx === 0 ? 'active-back' : ''}" onclick="setBackSlot(0, ${p.id})">背後1</button>
          <button class="btn-sm ${backIdx === 1 ? 'active-back' : ''}" onclick="setBackSlot(1, ${p.id})">背後2</button>
        </div>
      </div>
    `;
  }).join('');

  const opts = game.pets.map(p => {
    const tag = p.lv >= MIN_BREED_LV ? '✓可配合' : `未滿Lv.${MIN_BREED_LV}`;
    return `<option value="${p.id}">${p.name}【${p.family}】+${p.plus} Lv.${p.lv} (${tag})</option>`;
  }).join('');
  document.getElementById('breedParentA').innerHTML = opts;
  document.getElementById('breedParentB').innerHTML = opts;
  if (game.pets.length > 1) document.getElementById('breedParentB').selectedIndex = 1;
  updateBreedPreview();
}

function updateBreedPreview() {
  const idA = Number(document.getElementById('breedParentA').value);
  const idB = Number(document.getElementById('breedParentB').value);
  const previewEl = document.getElementById('breedPreview');
  const btn = document.getElementById('btnDoBreed');

  if (idA === idB) {
    previewEl.innerHTML = '<span style="color:#f87171;">請選擇兩隻不同的怪物進行配合（需先在野外收服第二隻夥伴）。</span>';
    btn.classList.add('btn-breed-disabled');
    return;
  }
  const pA = game.pets.find(p => p.id === idA);
  const pB = game.pets.find(p => p.id === idB);

  const lvOk = pA.lv >= MIN_BREED_LV && pB.lv >= MIN_BREED_LV;
  if (!lvOk) {
    btn.classList.add('btn-breed-disabled');
    const lack = [];
    if (pA.lv < MIN_BREED_LV) lack.push(`${pA.name} (目前 Lv.${pA.lv})`);
    if (pB.lv < MIN_BREED_LV) lack.push(`${pB.name} (目前 Lv.${pB.lv})`);
    previewEl.innerHTML = `
      <div style="color:#f87171; font-weight:bold;">⛔ 等級不足，無法配合！</div>
      <div style="font-size:11.5px; color:#fca5a5; margin-top:3px;">雙方怪物皆須練到 <strong>Lv.${MIN_BREED_LV}</strong> 以上（未達標：${lack.join('、')}）。</div>
    `;
    return;
  }

  btn.classList.remove('btn-breed-disabled');
  const childSpecies = resolveBreedSpecies(pA, pB);
  const newPlus = pA.plus + pB.plus + 1;
  const initAtk = Math.floor((pA.atk + pB.atk) / 4) + DQM_SPECIES[childSpecies].base.atk;
  const initInt = Math.floor((pA.int + pB.int) / 4) + DQM_SPECIES[childSpecies].base.int;
  const inherited = Array.from(new Set([...pA.skills, ...pB.skills])).slice(0, 8);

  const hint = getBreedHint(pA, pB);
  previewEl.innerHTML = `
    <div>誕生預測：<strong style="color:#facc15;">${childSpecies} (+${newPlus})</strong>【${DQM_SPECIES[childSpecies].family}】（等級上限 Lv.${Math.min(99, 20 + newPlus * 5)}）</div>
    <div style="font-size:11px; color:#93c5fd;">初期預估：攻 ${initAtk} / 賢 ${initInt} ｜ 繼承特技：${inherited.join('、')}</div>
    ${hint ? `<div style="font-size:11px; color:#fbbf24; margin-top:3px;">💡 ${hint}</div>` : ''}
  `;
}

function doBreed() {
  const idA = Number(document.getElementById('breedParentA').value);
  const idB = Number(document.getElementById('breedParentB').value);
  if (idA === idB) { alert('請選擇兩隻不同的怪物！'); return; }

  const pA = game.pets.find(p => p.id === idA);
  const pB = game.pets.find(p => p.id === idB);

  if (pA.lv < MIN_BREED_LV || pB.lv < MIN_BREED_LV) {
    alert(`配合條件未達成！雙方怪物最少都要練到 Lv.${MIN_BREED_LV} 才可以合成。
（目前：${pA.name} Lv.${pA.lv}、${pB.name} Lv.${pB.lv}）`);
    return;
  }
  if (game.gold < 300) { alert('銀幣不足 300！'); return; }

  game.gold -= 300;

  const childSpecies = resolveBreedSpecies(pA, pB);
  const spBase = DQM_SPECIES[childSpecies].base;
  const newPlus = pA.plus + pB.plus + 1;

  const initStats = {
    hp: Math.min(999, Math.floor((pA.maxHp + pB.maxHp) / 4) + spBase.hp),
    mp: Math.min(999, Math.floor((pA.maxMp + pB.maxMp) / 4) + spBase.mp),
    atk: Math.min(999, Math.floor((pA.atk + pB.atk) / 4) + spBase.atk),
    def: Math.min(999, Math.floor((pA.def + pB.def) / 4) + spBase.def),
    agl: Math.min(999, Math.floor((pA.agl + pB.agl) / 4) + spBase.agl),
    int: Math.min(999, Math.floor((pA.int + pB.int) / 4) + spBase.int)
  };
  const inheritedSkills = Array.from(new Set([...pA.skills, ...pB.skills])).slice(0, 8);
  const child = createDqmMonster(childSpecies, newPlus, inheritedSkills, initStats);

  game.pets = game.pets.filter(p => p.id !== idA && p.id !== idB);
  game.pets.push(child);

  if (!game.pets.some(p => p.id === game.mainPetId)) game.mainPetId = child.id;
  game.backPetIds = game.pets.filter(p => p.id !== game.mainPetId).slice(0, 2).map(p => p.id);

  renderPetModal();
  addLog(`[配合成功] 誕生了「${child.name} (+${child.plus})」，繼承 ${child.skills.length} 個特技！`, 'log-dqm');
}

window.addEventListener('keydown', e => { game.keys[e.key] = true; game.keys[e.code] = true; });
window.addEventListener('keyup', e => { game.keys[e.key] = false; game.keys[e.code] = false; });
window.addEventListener('blur', () => { game.keys = {}; });

canvas.addEventListener('mousedown', e => {
  canvas.focus();
  const camX = game.tamer.x - canvas.width * 0.48;
  const camY = game.tamer.y - canvas.height * 0.48;
  game.clickTarget = {
    x: Math.max(40, Math.min(WORLD_W - 40, e.clientX + camX)),
    y: Math.max(40, Math.min(WORLD_H - 40, e.clientY + camY))
  };
  setAfkState(false, false);
});

spawnMonsters();
addLog('[系統] 歡迎來到《勇者鬥惡龍怪物仙境 v4》！地圖已劃分九大族系棲地，收服不同族系夥伴後，可在配合神殿依「族系×族系」規則培育合成種與進化種！', 'log-sys');
addLog('[系統] 點右上「📖 配合指南」可查看完整配合表、同族進化鏈與特殊配合配方！', 'log-dqm');
canvas.focus();

let lastTime = performance.now();
function loop(now) {
  const dt = Math.min(0.05, (now - lastTime) / 1000);
  lastTime = now;
  update(dt);
  render();
  requestAnimationFrame(loop);
}
requestAnimationFrame(loop);
</script>
<script type="module" src="https://static.cloudflareinsights.com/beacon.min.js/vce701823e78c4301a35b7e07294d87301792088814092" integrity="sha512-UKNk8GbxkABxKcXYuLkO16EleLGUkcvJWtpSNmExE0Too3ZaFAxTscNWEc1OdAv5/BikHawapSCaiD2XCmp+Bw==" data-cf-beacon='{"version":"2024.11.0","token":"4edd5f8ec12a48cfa682ab8261b80a79","spa":2}' crossorigin="anonymous"></script>
</body>
</html>
