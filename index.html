<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>宝可梦像素伙伴 · 学习助手 | 支付解锁自定义</title>
    <link href="https://fonts.googleapis.com/css2?family=Google+Sans:wght@400;500;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Google Sans', system-ui, sans-serif; background: #f8f9fa; padding: 24px 16px; color: #202124; }
        .app-container { max-width: 800px; margin: 0 auto; }
        .page { display: none; animation: fade 0.2s ease; }
        .active-page { display: block; }
        @keyframes fade { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: translateY(0); } }
        .bottom-nav { display: flex; justify-content: center; gap: 16px; margin-top: 32px; background: white; padding: 8px 16px; border-radius: 48px; box-shadow: 0 1px 3px rgba(0,0,0,0.1); width: fit-content; margin-left: auto; margin-right: auto; }
        .nav-item { padding: 8px 20px; border-radius: 32px; cursor: pointer; font-weight: 500; font-size: 0.9rem; color: #5f6368; transition: all 0.2s; }
        .nav-item.active { background: #e8f0fe; color: #1a73e8; }
        .card { background: white; border-radius: 28px; padding: 24px; margin-bottom: 24px; box-shadow: 0 1px 2px rgba(0,0,0,0.05), 0 4px 12px rgba(0,0,0,0.05); }
        .card-title { font-size: 1.25rem; font-weight: 500; margin-bottom: 16px; display: flex; align-items: center; gap: 8px; }
        .support-btn { background: #1a73e8; color: white; border: none; padding: 10px 20px; border-radius: 24px; font-weight: 500; font-size: 0.9rem; cursor: pointer; width: 100%; transition: background 0.2s; }
        .spirit-card { background: white; border-radius: 28px; padding: 24px; margin-bottom: 24px; box-shadow: 0 1px 2px rgba(0,0,0,0.05), 0 4px 12px rgba(0,0,0,0.05); }
        .spirit-header { display: flex; gap: 24px; align-items: center; flex-wrap: wrap; }
        .pixel-sprite { background: #f1f3f4; border-radius: 48px; padding: 16px; display: flex; align-items: center; justify-content: center; min-width: 128px; min-height: 128px; animation: floatAndBreath 3s ease-in-out infinite; box-shadow: 0 0 0 0 rgba(26,115,232,0.4); }
        @keyframes floatAndBreath { 0% { transform: translateY(0px) scale(1) rotate(0deg); box-shadow: 0 0 0 0 rgba(26,115,232,0); } 50% { transform: translateY(-8px) scale(1.02) rotate(0.5deg); box-shadow: 0 0 15px 5px rgba(26,115,232,0.3); } 100% { transform: translateY(0px) scale(1) rotate(0deg); box-shadow: 0 0 0 0 rgba(26,115,232,0); } }
        .pixel-sprite img { width: 96px; height: 96px; image-rendering: crisp-edges; image-rendering: pixelated; filter: drop-shadow(0 2px 4px rgba(0,0,0,0.2)); }
        .spirit-info { flex: 1; }
        .spirit-name { font-size: 1.6rem; font-weight: 500; color: #202124; }
        .spirit-level { background: #e8eaed; display: inline-block; padding: 4px 12px; border-radius: 20px; font-size: 0.75rem; margin-top: 6px; }
        .exp-bar { background: #e8eaed; border-radius: 12px; height: 8px; margin: 12px 0; overflow: hidden; }
        .exp-fill { background: #1a73e8; width: 0%; height: 100%; border-radius: 12px; transition: width 0.3s; }
        .talk-bubble { background: #f1f3f4; border-radius: 24px; padding: 12px 16px; margin-top: 16px; font-size: 0.85rem; color: #5f6368; }
        .branch-options { display: flex; gap: 16px; flex-wrap: wrap; margin-top: 8px; }
        .branch-card { flex: 1; background: #f8f9fa; border-radius: 24px; padding: 12px; text-align: center; cursor: pointer; transition: all 0.2s; border: 1px solid #e8eaed; }
        .branch-card.selected { background: #e8f0fe; border-color: #1a73e8; }
        .branch-card img { width: 64px; height: 64px; margin-bottom: 8px; image-rendering: pixelated; }
        .branch-name { font-weight: 500; }
        .branch-type { font-size: 0.7rem; color: #5f6368; }
        .evo-chain { display: flex; gap: 16px; justify-content: space-around; flex-wrap: wrap; margin-top: 12px; }
        .evo-stage { text-align: center; flex: 1; background: #f8f9fa; border-radius: 20px; padding: 12px; }
        .evo-stage.current { background: #e8f0fe; }
        .evo-stage img { width: 64px; height: 64px; margin-bottom: 6px; image-rendering: pixelated; }
        .evo-name { font-size: 0.75rem; font-weight: 500; }
        .todo-input-group { display: flex; gap: 12px; flex-wrap: wrap; margin-bottom: 20px; }
        .todo-input { flex: 2; padding: 12px 16px; border: 1px solid #dadce0; border-radius: 28px; font-size: 0.9rem; font-family: inherit; }
        .todo-input:focus { outline: none; border-color: #1a73e8; }
        .level-select { padding: 12px 16px; border: 1px solid #dadce0; border-radius: 28px; background: white; }
        .edit-btn { background: #1a73e8; color: white; border: none; padding: 8px 20px; border-radius: 24px; font-weight: 500; cursor: pointer; font-family: inherit; }
        .todo-list { max-height: 320px; overflow-y: auto; }
        .todo-item { background: #f8f9fa; border-radius: 20px; padding: 12px 16px; margin-bottom: 10px; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 8px; }
        .todo-text { flex: 2; }
        .complete-btn, .modify-btn { background: transparent; border: none; padding: 6px 12px; border-radius: 20px; cursor: pointer; font-weight: 500; }
        .complete-btn { color: #34a853; }
        .modify-btn { color: #ea4335; }
        .timer-display { font-size: 2.8rem; font-weight: 500; font-family: monospace; text-align: center; margin: 16px 0; color: #1a73e8; }
        .timer-control { display: flex; gap: 12px; justify-content: center; flex-wrap: wrap; }
        .timer-btn { background: #e8eaed; border: none; padding: 8px 20px; border-radius: 24px; cursor: pointer; font-weight: 500; }
        .record-list { max-height: 260px; overflow-y: auto; }
        .record-item { padding: 8px 0; border-bottom: 1px solid #e8eaed; cursor: pointer; font-size: 0.85rem; }
        .payment-modal { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.7); display: flex; align-items: center; justify-content: center; z-index: 10000; }
        .payment-container { background: white; border-radius: 32px; padding: 24px; max-width: 90%; width: 300px; text-align: center; box-shadow: 0 20px 35px rgba(0,0,0,0.2); }
        .payment-container h3 { margin-bottom: 16px; }
        .pay-btn { background: #1a73e8; color: white; border: none; padding: 10px 20px; border-radius: 28px; font-weight: 500; margin: 12px 8px; cursor: pointer; }
        .cancel-btn { background: #e8eaed; color: #202124; }
        .custom-upload-btn { margin-top: 16px; width: 100%; background: #e8eaed; color: #202124; }
        .custom-upload-btn:hover { background: #dadce0; }
    </style>
</head>
<body>
<div class="app-container">
    <!-- 日常页面 -->
    <div id="pageDaily" class="page active-page">
        <div class="card">
            <div class="card-title">📋 日常任务</div>
            <div class="todo-input-group">
                <input type="text" id="dailyTaskName" placeholder="任务名称" class="todo-input">
                <select id="dailyTaskLevel" class="level-select">
                    <option value="1">⭐ 1级 (10经验)</option>
                    <option value="2">⭐⭐ 2级 (20经验)</option>
                    <option value="3">⭐⭐⭐ 3级 (30经验)</option>
                </select>
                <button id="addDailyTask" class="edit-btn">添加</button>
            </div>
            <div id="dailyTodoList" class="todo-list"></div>
            <div style="font-size:0.7rem; margin-top:12px; color:#5f6368;">⚠️ 任务添加后不可直接修改，修改会导致精灵退化</div>
        </div>
        <div class="card">
            <div class="card-title">⏲️ 专注计时器</div>
            <div class="timer-display" id="timerDisplay">25:00</div>
            <div class="timer-control">
                <input type="number" id="setMinutes" value="25" min="1" style="width:80px; border-radius:24px; border:1px solid #dadce0; padding:6px 8px;">
                <button id="applyTimer" class="timer-btn">设定</button>
                <button id="timerStart" class="timer-btn">开始</button>
                <button id="timerPause" class="timer-btn">暂停</button>
                <button id="timerReset" class="timer-btn">重置</button>
            </div>
        </div>
        <div class="card">
            <div class="card-title">☕ 支持作者</div>
            <button class="support-btn" id="supportBtn">赞助支持</button>
        </div>
    </div>

    <!-- 精灵页面 -->
    <div id="pageSpirit" class="page">
        <div class="spirit-card">
            <div class="spirit-header">
                <div class="pixel-sprite">
                    <img id="spiritImg" src="https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/4.png" alt="精灵">
                </div>
                <div class="spirit-info">
                    <div class="spirit-name" id="spiritName">小火龙</div>
                    <div><span class="spirit-level" id="spiritLevel">Lv.1</span></div>
                    <div class="exp-bar"><div class="exp-fill" id="expFill"></div></div>
                    <div>✨ 经验: <span id="expValue">0</span>/<span id="expNeeded">100</span></div>
                </div>
            </div>
            <div class="talk-bubble" id="talkBubble">✨ 选择伙伴，完成任务让它进化吧！</div>
            <button id="customUploadBtn" class="edit-btn custom-upload-btn" style="background:#e8eaed; color:#202124;">📷 自定义精灵 (￥5)</button>
        </div>

        <div class="card">
            <div class="card-title">🌟 选择你的初始伙伴</div>
            <div class="branch-options" id="branchOptions"></div>
        </div>

        <div class="card">
            <div class="card-title">🌿 三阶进化预览 (15级 / 30级)</div>
            <div id="evolutionChain" class="evo-chain"></div>
        </div>

        <div class="card">
            <div class="card-title">📜 经验记录</div>
            <div id="recordList" class="record-list"></div>
        </div>
    </div>

    <!-- 副本页面 -->
    <div id="pageDungeon" class="page">
        <div class="card">
            <div class="card-title">⚔️ 自由副本 · 永久保留</div>
            <div class="todo-input-group">
                <input type="text" id="dungeonTaskName" placeholder="副本名称" class="todo-input">
                <select id="dungeonTaskLevel" class="level-select">
                    <option value="1">⭐ 1级 (10经验)</option>
                    <option value="2">⭐⭐ 2级 (20经验)</option>
                    <option value="3">⭐⭐⭐ 3级 (30经验)</option>
                </select>
                <button id="addDungeonTask" class="edit-btn">添加</button>
            </div>
            <div id="dungeonTodoList" class="todo-list"></div>
        </div>
    </div>

    <div class="bottom-nav">
        <div class="nav-item" data-page="daily">📖 日常</div>
        <div class="nav-item" data-page="spirit">🐣 精灵</div>
        <div class="nav-item" data-page="dungeon">⚔️ 副本</div>
    </div>
</div>

<script>
    // ==================== 配置区 ====================
    // 👇 请将下面的微信号改成您自己的微信ID
    const MY_WECHAT_ID = " wxid_40i0xfg3uvzm22  ";   // 例如 "zhangsan123"

    // ==================== 宝可梦像素精灵数据 ====================
    const BRANCHES = {
        fire: { name: "小火龙", type: "🔥 火系", ids: [4,5,6], names: ["小火龙","火恐龙","喷火龙"] },
        water: { name: "杰尼龟", type: "💧 水系", ids: [7,8,9], names: ["杰尼龟","卡咪龟","水箭龟"] },
        grass: { name: "妙蛙种子", type: "🌿 草系", ids: [1,2,3], names: ["妙蛙种子","妙蛙草","妙蛙花"] }
    };
    
    let pet = { level: 1, exp: 0, maxExp: 100, branchId: "fire" };
    let dailyTasks = [], dungeonTasks = [], expRecords = [];
    let nextTaskId = 1;
    let customSpriteData = { fire: [null,null,null], water: [null,null,null], grass: [null,null,null] };
    let isCustomUnlocked = localStorage.getItem('customUnlocked') === 'true';
    
    function getStage(level) {
        if (level >= 30) return 2;
        if (level >= 15) return 1;
        return 0;
    }
    function getCurrentSpriteUrl() {
        let stage = getStage(pet.level);
        let custom = customSpriteData[pet.branchId]?.[stage];
        if (custom) return custom;
        let id = BRANCHES[pet.branchId].ids[stage];
        return `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/${id}.png`;
    }
    function getCurrentName() {
        let stage = getStage(pet.level);
        return BRANCHES[pet.branchId].names[stage];
    }
    function updateSpiritUI() {
        document.getElementById('spiritImg').src = getCurrentSpriteUrl();
        document.getElementById('spiritName').innerText = getCurrentName();
        document.getElementById('spiritLevel').innerText = `Lv.${pet.level}`;
        let percent = (pet.exp / pet.maxExp)*100;
        document.getElementById('expFill').style.width = `${percent}%`;
        document.getElementById('expValue').innerText = pet.exp;
        document.getElementById('expNeeded').innerText = pet.maxExp;
        renderEvolutionPreview();
        saveData();
    }
    function renderEvolutionPreview() {
        let container = document.getElementById('evolutionChain');
        let stages = ['幼年 (1-14级)', '成长 (15-29级)', '完全体 (30级以上)'];
        let html = '';
        for(let i=0; i<3; i++) {
            let isCur = (i === getStage(pet.level));
            let imgUrl = customSpriteData[pet.branchId]?.[i] || `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/${BRANCHES[pet.branchId].ids[i]}.png`;
            html += `<div class="evo-stage ${isCur?'current':''}">
                        <img src="${imgUrl}" width="64" height="64">
                        <div class="evo-name">${BRANCHES[pet.branchId].names[i]}</div>
                        <div class="evo-name" style="font-size:0.65rem;">${stages[i]}</div>
                    </div>`;
        }
        container.innerHTML = html;
    }
    
    function addExperience(amount, taskName) {
        let newExp = pet.exp + amount;
        let leveled = false;
        let oldStage = getStage(pet.level);
        while(newExp >= pet.maxExp && pet.level < 50) {
            newExp -= pet.maxExp;
            pet.level++;
            leveled = true;
            pet.maxExp = Math.min(100 + (pet.level-1)*15, 600);
        }
        pet.exp = newExp;
        if(pet.exp > pet.maxExp) pet.exp = pet.maxExp;
        let newStage = getStage(pet.level);
        if(newStage > oldStage) leveled = true;
        updateSpiritUI();
        expRecords.unshift({ taskName, expGain: amount, timestamp: Date.now() });
        if(expRecords.length>30) expRecords.pop();
        renderRecords();
        let msg = leveled ? `🎉 恭喜！进化到${getCurrentName()}！` : `✅ 完成「${taskName}」获得 +${amount} 经验！`;
        document.getElementById('talkBubble').innerHTML = `<i class="fas fa-comment-dots"></i> ${msg}`;
        saveData();
        return true;
    }
    
    function degradePet() {
        if(pet.level<=1) return false;
        pet.level = Math.max(1, pet.level-1);
        pet.maxExp = Math.min(100 + (pet.level-1)*15, 600);
        pet.exp = Math.floor(pet.maxExp * 0.8);
        updateSpiritUI();
        document.getElementById('talkBubble').innerHTML = `😢 因为修改任务，退化到 Lv.${pet.level}`;
        saveData();
        return true;
    }
    
    // 日常任务
    function renderDaily() {
        let container = document.getElementById('dailyTodoList');
        if(!dailyTasks.length){ container.innerHTML='<div style="text-align:center; color:#5f6368;">✨ 暂无日常任务</div>'; return; }
        container.innerHTML = dailyTasks.map(t=>`
            <div class="todo-item">
                <div class="todo-text ${t.completed?'completed':''}" style="${t.completed?'text-decoration:line-through; color:#9aa0a6;':''}">${escapeHtml(t.name)}</div>
                <span style="background:#e8eaed; padding:2px 8px; border-radius:20px; font-size:0.7rem;">⭐${t.level}</span>
                <div>
                    ${!t.completed?`<button class="complete-btn" data-id="${t.id}">✅ 完成</button>`:''}
                    <button class="modify-btn" data-id="${t.id}">✏️ 修改</button>
                </div>
            </div>
        `).join('');
        document.querySelectorAll('#dailyTodoList .complete-btn').forEach(btn=>{ btn.onclick = ()=>completeDaily(parseInt(btn.dataset.id)); });
        document.querySelectorAll('#dailyTodoList .modify-btn').forEach(btn=>{ btn.onclick = ()=>modifyDaily(parseInt(btn.dataset.id)); });
    }
    function completeDaily(id) {
        let t = dailyTasks.find(t=>t.id===id);
        if(t && !t.completed && addExperience(t.level*10, t.name)) {
            t.completed = true;
            saveData();
            renderDaily();
        }
    }
    function modifyDaily(id) {
        if(confirm('修改会退化精灵，确定？')) {
            let idx = dailyTasks.findIndex(t=>t.id===id);
            if(idx>=0 && degradePet()) {
                dailyTasks.splice(idx,1);
                saveData();
                renderDaily();
            }
        }
    }
    function addDailyTask() {
        let name = document.getElementById('dailyTaskName').value.trim();
        let level = parseInt(document.getElementById('dailyTaskLevel').value);
        if(!name) return;
        if(confirm(`添加「${name}」后将锁定，修改会退化精灵。继续吗？`)) {
            dailyTasks.push({ id: nextTaskId++, name, level, completed: false });
            saveData(); renderDaily(); document.getElementById('dailyTaskName').value='';
        }
    }
    
    // 副本任务
    function renderDungeon() {
        let container = document.getElementById('dungeonTodoList');
        if(!dungeonTasks.length){ container.innerHTML='<div style="text-align:center; color:#5f6368;">⚔️ 暂无副本</div>'; return; }
        container.innerHTML = dungeonTasks.map(t=>`
            <div class="todo-item">
                <div class="todo-text ${t.completed?'completed':''}" style="${t.completed?'text-decoration:line-through; color:#9aa0a6;':''}">${escapeHtml(t.name)}</div>
                <span style="background:#e8eaed; padding:2px 8px; border-radius:20px; font-size:0.7rem;">⭐${t.level}</span>
                ${!t.completed?`<button class="complete-dungeon" data-id="${t.id}">✅ 完成</button>`:''}
            </div>
        `).join('');
        document.querySelectorAll('.complete-dungeon').forEach(btn=>{ btn.onclick = ()=>completeDungeon(parseInt(btn.dataset.id)); });
    }
    function completeDungeon(id) {
        let t = dungeonTasks.find(t=>t.id===id);
        if(t && !t.completed && addExperience(t.level*10, t.name)) {
            t.completed = true;
            saveData();
            renderDungeon();
        }
    }
    function addDungeonTask() {
        let name = document.getElementById('dungeonTaskName').value.trim();
        let level = parseInt(document.getElementById('dungeonTaskLevel').value);
        if(!name) return;
        dungeonTasks.push({ id: nextTaskId++, name, level, completed: false });
        saveData(); renderDungeon(); document.getElementById('dungeonTaskName').value='';
    }
    
    function renderRecords() {
        let container = document.getElementById('recordList');
        if(!expRecords.length){ container.innerHTML='<div style="text-align:center; color:#5f6368;">暂无记录</div>'; return; }
        container.innerHTML = expRecords.slice(0,20).map((rec,idx)=>`
            <div class="record-item" data-idx="${idx}">
                📌 ${rec.taskName} +${rec.expGain}  ${new Date(rec.timestamp).toLocaleTimeString()}
            </div>
        `).join('');
        document.querySelectorAll('.record-item').forEach(el=>{
            el.onclick = ()=>{
                let rec = expRecords[parseInt(el.dataset.idx)];
                alert(`任务：${rec.taskName}\n获得经验：${rec.expGain}\n时间：${new Date(rec.timestamp).toLocaleString()}`);
            };
        });
    }
    
    function renderBranchSelector() {
        let container = document.getElementById('branchOptions');
        let html = '';
        for(let [id,branch] of Object.entries(BRANCHES)) {
            let selected = pet.branchId===id;
            let imgUrl = `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/${branch.ids[0]}.png`;
            html += `<div class="branch-card ${selected?'selected':''}" data-branch="${id}">
                        <img src="${imgUrl}">
                        <div class="branch-name">${branch.name}</div>
                        <div class="branch-type">${branch.type}</div>
                    </div>`;
        }
        container.innerHTML = html;
        document.querySelectorAll('.branch-card').forEach(card=>{
            card.onclick = ()=>{
                let newBranch = card.dataset.branch;
                if(pet.branchId !== newBranch && confirm(`更换伙伴会重置等级和经验，确定吗？`)) {
                    pet.branchId = newBranch;
                    pet.level = 1;
                    pet.exp = 0;
                    pet.maxExp = 100;
                    updateSpiritUI();
                    renderBranchSelector();
                    saveData();
                }
            };
        });
    }
    
    // ==================== 支付系统（纯文字，无需二维码） ====================
    function showPaymentModal(onSuccess) {
        const modalDiv = document.createElement('div');
        modalDiv.className = 'payment-modal';
        modalDiv.innerHTML = `
            <div class="payment-container">
                <h3><i class="fab fa-weixin" style="color:#2dc100;"></i> 微信支付</h3>
                <p>请转账 <strong>¥5.00</strong> 至微信号：</p>
                <p style="font-size:1.2rem; font-weight:bold; background:#f1f3f4; padding:8px; border-radius:20px; margin:12px 0;">${MY_WECHAT_ID}</p>
                <p>转账成功后点击下方按钮解锁功能</p>
                <div>
                    <button class="pay-btn" id="confirmPaidBtn">✅ 我已支付</button>
                    <button class="pay-btn cancel-btn" id="cancelPayBtn">取消</button>
                </div>
                <p style="font-size:0.7rem; margin-top:12px;">（如未收到解锁，请检查网络后重试）</p>
            </div>
        `;
        document.body.appendChild(modalDiv);
        const confirmBtn = modalDiv.querySelector('#confirmPaidBtn');
        const cancelBtn = modalDiv.querySelector('#cancelPayBtn');
        const closeModal = () => modalDiv.remove();
        confirmBtn.onclick = () => {
            localStorage.setItem('customUnlocked', 'true');
            isCustomUnlocked = true;
            alert('支付成功！感谢您的支持，现在可以使用自定义精灵功能了！');
            closeModal();
            if (onSuccess) onSuccess();
        };
        cancelBtn.onclick = closeModal;
        modalDiv.onclick = (e) => { if (e.target === modalDiv) closeModal(); };
    }
    
    function openCustomEditor() {
        const input = document.createElement('input');
        input.type = 'file';
        input.accept = 'image/*';
        input.onchange = (e) => {
            const file = e.target.files[0];
            if(file) {
                const reader = new FileReader();
                reader.onload = (ev) => {
                    const imgUrl = ev.target.result;
                    let stage = getStage(pet.level);
                    if(!customSpriteData[pet.branchId]) customSpriteData[pet.branchId] = [null,null,null];
                    customSpriteData[pet.branchId][stage] = imgUrl;
                    updateSpiritUI();
                    saveData();
                    alert('精灵图片已更新！');
                };
                reader.readAsDataURL(file);
            }
        };
        input.click();
    }
    
    function handleCustomUploadClick() {
        if (isCustomUnlocked) {
            openCustomEditor();
        } else {
            showPaymentModal(() => {
                openCustomEditor();
            });
        }
    }
    
    function handleSupportClick() {
        showPaymentModal(() => {
            alert('感谢您的赞助！这将激励我做得更好。');
        });
    }
    
    function saveData() {
        let data = {
            pet: { level: pet.level, exp: pet.exp, maxExp: pet.maxExp, branchId: pet.branchId },
            dailyTasks, dungeonTasks, expRecords, nextTaskId, customSpriteData
        };
        localStorage.setItem('pokemonSpiritData', JSON.stringify(data));
    }
    function loadData() {
        let raw = localStorage.getItem('pokemonSpiritData');
        if(raw) {
            try {
                let data = JSON.parse(raw);
                pet = data.pet;
                dailyTasks = data.dailyTasks || [];
                dungeonTasks = data.dungeonTasks || [];
                expRecords = data.expRecords || [];
                nextTaskId = data.nextTaskId || 1;
                customSpriteData = data.customSpriteData || { fire:[null,null,null], water:[null,null,null], grass:[null,null,null] };
                pet.maxExp = pet.maxExp || Math.min(100 + (pet.level-1)*15, 600);
                if(pet.exp > pet.maxExp) pet.exp = pet.maxExp;
            } catch(e) {}
        } else {
            pet = { level: 1, exp: 0, maxExp: 100, branchId: "fire" };
            dailyTasks = [];
            dungeonTasks = [];
            expRecords = [];
            nextTaskId = 1;
            customSpriteData = { fire:[null,null,null], water:[null,null,null], grass:[null,null,null] };
        }
        updateSpiritUI();
        renderBranchSelector();
        renderDaily();
        renderDungeon();
        renderRecords();
    }
    
    // 计时器
    let timerSeconds = 25*60, timerInterval = null;
    function updateTimerDisplay() {
        let m = Math.floor(timerSeconds/60), s = timerSeconds%60;
        document.getElementById('timerDisplay').innerText = `${m.toString().padStart(2,'0')}:${s.toString().padStart(2,'0')}`;
    }
    function applyTimer() { timerSeconds = (parseInt(document.getElementById('setMinutes').value)||25)*60; updateTimerDisplay(); }
    function startTimer() {
        if(timerInterval) return;
        timerInterval = setInterval(()=>{
            if(timerSeconds<=0) {
                clearInterval(timerInterval); timerInterval=null;
                alert('专注时间到！');
                return;
            }
            timerSeconds--;
            updateTimerDisplay();
        },1000);
    }
    function pauseTimer() { clearInterval(timerInterval); timerInterval=null; }
    function resetTimer() { pauseTimer(); applyTimer(); }
    document.getElementById('applyTimer').onclick = applyTimer;
    document.getElementById('timerStart').onclick = startTimer;
    document.getElementById('timerPause').onclick = pauseTimer;
    document.getElementById('timerReset').onclick = resetTimer;
    applyTimer();
    
    document.getElementById('addDailyTask').onclick = addDailyTask;
    document.getElementById('addDungeonTask').onclick = addDungeonTask;
    document.getElementById('customUploadBtn').onclick = handleCustomUploadClick;
    document.getElementById('supportBtn').onclick = handleSupportClick;
    
    function switchPage(pageId) {
        document.querySelectorAll('.page').forEach(p=>p.classList.remove('active-page'));
        document.getElementById(`page${pageId.charAt(0).toUpperCase()+pageId.slice(1)}`).classList.add('active-page');
        document.querySelectorAll('.nav-item').forEach(n=>n.classList.remove('active'));
        document.querySelector(`.nav-item[data-page="${pageId}"]`).classList.add('active');
        if(pageId === 'spirit') updateSpiritUI();
    }
    document.querySelectorAll('.nav-item').forEach(btn=>{
        btn.onclick = ()=>switchPage(btn.dataset.page);
    });
    
    function escapeHtml(str) { return str.replace(/[&<>]/g, m=>({ '&':'&amp;', '<':'&lt;', '>':'&gt;' }[m])); }
    
    loadData();
    switchPage('daily');
</script>
</body>
</html>
