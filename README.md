<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>مصمم غرفتي المجاني</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        
        body {
            font-family: Arial, sans-serif;
            direction: rtl;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            background: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }
        
        header {
            background: #2c3e50;
            color: white;
            padding: 20px;
            text-align: center;
        }
        
        h1 {
            margin-bottom: 10px;
            font-size: 24px;
        }
        
        .app-body {
            display: flex;
            min-height: 600px;
        }
        
        /* الشريط الجانبي */
        .sidebar {
            width: 250px;
            background: #f8f9fa;
            padding: 15px;
            border-left: 1px solid #dee2e6;
        }
        
        .category-tabs {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-bottom: 15px;
        }
        
        .tab {
            padding: 8px 12px;
            background: white;
            border: 2px solid #3498db;
            border-radius: 20px;
            cursor: pointer;
            font-size: 14px;
            transition: all 0.3s;
        }
        
        .tab.active {
            background: #3498db;
            color: white;
        }
        
        .furniture-list {
            display: flex;
            flex-direction: column;
            gap: 10px;
        }
        
        .furniture-item {
            background: white;
            padding: 15px;
            border-radius: 8px;
            cursor: grab;
            text-align: center;
            border: 2px dashed #3498db;
            transition: transform 0.3s;
        }
        
        .furniture-item:hover {
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }
        
        .furniture-icon {
            font-size: 32px;
            margin-bottom: 8px;
        }
        
        .furniture-name {
            font-weight: bold;
            margin-bottom: 5px;
        }
        
        /* منطقة التصميم */
        .design-area {
            flex: 1;
            padding: 20px;
            background: #ecf0f1;
        }
        
        .tools {
            display: flex;
            gap: 10px;
            margin-bottom: 15px;
            flex-wrap: wrap;
        }
        
        button {
            background: #3498db;
            color: white;
            border: none;
            padding: 10px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 14px;
        }
        
        button:hover {
            background: #2980b9;
        }
        
        .room-space {
            width: 100%;
            height: 500px;
            background: white;
            border: 3px dashed #7f8c8d;
            border-radius: 10px;
            position: relative;
            overflow: auto;
        }
        
        .grid {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: 
                linear-gradient(rgba(0,0,0,0.05) 1px, transparent 1px),
                linear-gradient(90deg, rgba(0,0,0,0.05) 1px, transparent 1px);
            background-size: 40px 40px;
        }
        
        .placed-item {
            position: absolute;
            background: white;
            padding: 15px;
            border-radius: 8px;
            cursor: move;
            box-shadow: 0 3px 10px rgba(0,0,0,0.1);
            border: 2px solid #2ecc71;
            text-align: center;
            min-width: 100px;
        }
        
        .controls {
            display: flex;
            gap: 5px;
            margin-top: 10px;
            justify-content: center;
        }
        
        .control-btn {
            width: 25px;
            height: 25px;
            border-radius: 50%;
            border: none;
            background: #f1f1f1;
            cursor: pointer;
        }
        
        .stats {
            background: #34495e;
            color: white;
            padding: 10px;
            display: flex;
            justify-content: space-around;
        }
        
        @media (max-width: 768px) {
            .app-body {
                flex-direction: column;
            }
            .sidebar {
                width: 100%;
                height: 200px;
                overflow-x: auto;
                display: flex;
                flex-direction: column;
            }
            .furniture-list {
                flex-direction: row;
                overflow-x: auto;
                padding-bottom: 10px;
            }
            .furniture-item {
                min-width: 120px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>🎨 مصمم الغرف المجاني</h1>
            <p>اسحب وافلت لتصميم غرفتك</p>
        </header>
        
        <div class="app-body">
            <!-- القائمة الجانبية -->
            <div class="sidebar">
                <div class="category-tabs" id="categoryTabs"></div>
                <div class="furniture-list" id="furnitureList"></div>
            </div>
            
            <!-- منطقة التصميم -->
            <div class="design-area">
                <div class="tools">
                    <button onclick="saveDesign()">💾 حفظ</button>
                    <button onclick="loadDesign()">📂 فتح</button>
                    <button onclick="exportImage()">📷 تصدير</button>
                    <button onclick="clearRoom()">🗑️ مسح</button>
                </div>
                
                <div class="room-space" id="roomArea">
                    <div class="grid"></div>
                </div>
            </div>
        </div>
        
        <div class="stats">
            <span>عدد القطع: <span id="count">0</span></span>
            <span>مساحة: 6×5 أمتار</span>
            <span>🆓 مجاني 100%</span>
        </div>
    </div>

    <script>
        // البيانات الأساسية
        const furnitureDB = {
            "أسرة": [
                {id: 1, name: "سرير مفرد", icon: "🛏️", size: "90×200سم"},
                {id: 2, name: "سرير مزدوج", icon: "🛏️", size: "140×200سم"},
                {id: 3, name: "سرير كينج", icon: "🛏️", size: "180×200سم"},
            ],
            "أرائك": [
                {id: 4, name: "أريكة صغيرة", icon: "🛋️", size: "140×80سم"},
                {id: 5, name: "أريكة كبيرة", icon: "🛋️", size: "200×90سم"},
                {id: 6, name: "كرسي", icon: "💺", size: "80×80سم"},
            ],
            "تلفزيونات": [
                {id: 7, name: "تلفزيون 50 بوصة", icon: "📺", size: "110×65سم"},
                {id: 8, name: "تلفزيون 65 بوصة", icon: "📺", size: "145×85سم"},
            ],
            "طاولات": [
                {id: 9, name: "طاولة قهوة", icon: "🪑", size: "100×50سم"},
                {id: 10, name: "طاولة طعام", icon: "🍽️", size: "180×90سم"},
            ],
            "خزانات": [
                {id: 11, name: "خزانة ملابس", icon: "🚪", size: "180×220سم"},
                {id: 12, name: "خزانة كتب", icon: "📚", size: "120×200سم"},
            ]
        };

        let currentCategory = "أسرة";
        let itemsInRoom = [];
        let itemCounter = 100;

        // تهيئة التطبيق
        function init() {
            createTabs();
            loadCategory(currentCategory);
            
            // جعل منطقة الغرفة قابلة للسحب
            const room = document.getElementById('roomArea');
            room.addEventListener('dragover', handleDragOver);
            room.addEventListener('drop', handleDrop);
            
            loadDesign();
            updateCount();
            
            setTimeout(() => {
                alert("🎉 أهلاً! اسحب أي قطعة وأفلتها في الغرفة");
            }, 500);
        }

        // إنشاء التبويبات
        function createTabs() {
            const tabsDiv = document.getElementById('categoryTabs');
            Object.keys(furnitureDB).forEach(cat => {
                const tab = document.createElement('div');
                tab.className = 'tab';
                tab.textContent = cat;
                tab.onclick = () => {
                    document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
                    tab.classList.add('active');
                    currentCategory = cat;
                    loadCategory(cat);
                };
                tabsDiv.appendChild(tab);
            });
            document.querySelector('.tab').classList.add('active');
        }

        // تحميل فئة الأثاث
        function loadCategory(category) {
            const listDiv = document.getElementById('furnitureList');
            listDiv.innerHTML = '';
            
            furnitureDB[category].forEach(item => {
                const div = document.createElement('div');
                div.className = 'furniture-item';
                div.draggable = true;
                div.innerHTML = `
                    <div class="furniture-icon">${item.icon}</div>
                    <div class="furniture-name">${item.name}</div>
                    <div>${item.size}</div>
                `;
                
                div.addEventListener('dragstart', e => {
                    e.dataTransfer.setData('text/plain', JSON.stringify(item));
                });
                
                listDiv.appendChild(div);
            });
        }

        // التعامل مع السحب
        function handleDragOver(e) {
            e.preventDefault();
        }

        function handleDrop(e) {
            e.preventDefault();
            const data = e.dataTransfer.getData('text/plain');
            if (data) {
                const item = JSON.parse(data);
                const rect = e.target.getBoundingClientRect();
                const x = e.clientX - rect.left - 50;
                const y = e.clientY - rect.top - 50;
                
                addToRoom(item, x, y);
            }
        }

        // إضافة قطعة للغرفة
        function addToRoom(item, x, y) {
            const roomItem = {
                ...item,
                roomId: itemCounter++,
                x: Math.max(10, x),
                y: Math.max(10, y)
            };
            
            itemsInRoom.push(roomItem);
            renderRoom();
            saveDesign();
            updateCount();
        }

        // عرض الغرفة
        function renderRoom() {
            const roomDiv = document.getElementById('roomArea');
            roomDiv.innerHTML = '<div class="grid"></div>';
            
            itemsInRoom.forEach(item => {
                const div = document.createElement('div');
                div.className = 'placed-item';
                div.style.left = item.x + 'px';
                div.style.top = item.y + 'px';
                div.draggable = true;
                div.innerHTML = `
                    <div style="font-size: 24px">${item.icon}</div>
                    <div style="font-weight: bold">${item.name}</div>
                    <div style="font-size: 12px">${item.size}</div>
                    <div class="controls">
                        <button class="control-btn" onclick="removeItem(${item.roomId})">🗑️</button>
                        <button class="control-btn" onclick="changeColor(${item.roomId})">🎨</button>
                    </div>
                `;
                
                div.addEventListener('dragstart', e => {
                    e.dataTransfer.setData('text/plain', item.roomId);
                });
                
                div.addEventListener('dragend', e => {
                    const rect = roomDiv.getBoundingClientRect();
                    item.x = e.clientX - rect.left - 50;
                    item.y = e.clientY - rect.top - 50;
                    div.style.left = item.x + 'px';
                    div.style.top = item.y + 'px';
                    saveDesign();
                });
                
                roomDiv.appendChild(div);
            });
        }

        // التحكم بالقطع
        function removeItem(id) {
            itemsInRoom = itemsInRoom.filter(item => item.roomId !== id);
            renderRoom();
            saveDesign();
            updateCount();
        }

        function changeColor(id) {
            const colors = ['#3498db', '#2ecc71', '#e74c3c', '#f39c12', '#9b59b6'];
            const item = itemsInRoom.find(i => i.roomId === id);
            if (item) {
                const currentColor = item.color || '#2ecc71';
                const index = colors.indexOf(currentColor);
                item.color = colors[(index + 1) % colors.length];
                renderRoom();
                saveDesign();
            }
        }

        // حفظ التصميم
        function saveDesign() {
            const design = {
                items: itemsInRoom,
                saved: new Date().toLocaleString()
            };
            localStorage.setItem('myRoomDesign', JSON.stringify(design));
        }

        // تحميل التصميم
        function loadDesign() {
            const saved = localStorage.getItem('myRoomDesign');
            if (saved) {
                try {
                    const design = JSON.parse(saved);
                    itemsInRoom = design.items || [];
                    itemCounter = Math.max(...itemsInRoom.map(i => i.roomId), 100) + 1;
                    renderRoom();
                    updateCount();
                } catch (e) {
                    console.log('لا يوجد تصميم محفوظ');
                }
            }
        }

        // تصدير صورة
        function exportImage() {
            alert('📸 سيتم تصدير صورة التصميم');
            // في المستقبل: html2canvas
        }

        // مسح الغرفة
        function clearRoom() {
            if (confirm('هل تريد مسح كل القطع؟')) {
                itemsInRoom = [];
                renderRoom();
                saveDesign();
                updateCount();
            }
        }

        // تحديث العداد
        function updateCount() {
            document.getElementById('count').textContent = itemsInRoom.length;
        }

        // بدء البرنامج
        window.onload = init;
    </script>
</body>
</html>
