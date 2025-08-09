
<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1" />
  <title>นิวเด็กหอพระเครื่อง — เเบ่งปันพระเครื่อง</title>
  <style>
    :root {
      --accent: #b58900;
      --muted: #666;
    }
    * {
      box-sizing: border-box;
    }
    body {
      font-family: system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, 'Noto Sans Thai', sans-serif;
      margin: 0;
      background: #f7f7f8;
      color: #111;
      -webkit-text-size-adjust: 100%;
      -ms-text-size-adjust: 100%;
    }
    header {
      background: linear-gradient(90deg, #fffaf0, #fff4e0);
      padding: 18px 24px;
      border-bottom: 1px solid #eee;
    }
    nav {
      margin-top: 12px;
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
    }
    nav a {
      text-decoration: none;
      color: var(--accent);
      font-weight: 600;
      font-size: 14px;
      padding: 6px 12px;
      border-radius: 6px;
      background-color: #fff8dc;
      transition: background-color 0.3s ease;
      flex: 1 1 auto;
      text-align: center;
      min-width: 100px;
    }
    nav a:hover {
      background-color: #f5e19d;
    }
    .container {
      max-width: 1100px;
      margin: 20px auto;
      padding: 0 16px;
    }
    h1 {
      margin: 0 0 8px;
      font-size: 22px;
      line-height: 1.3;
    }
    .intro {
      color: var(--muted);
      margin-bottom: 16px;
      font-size: 16px;
      line-height: 1.4;
    }
    .controls {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      margin-bottom: 20px;
    }
    .search, .select, button.select {
      padding: 10px 14px;
      border: 1px solid #ddd;
      border-radius: 8px;
      font-size: 16px;
      font-family: inherit;
      flex-grow: 1;
      min-width: 120px;
    }
    button.select {
      cursor: pointer;
      background: var(--accent);
      border: none;
      color: #fff;
      font-weight: 700;
      transition: background-color 0.3s ease;
      flex-grow: 0;
      min-width: 100px;
    }
    button.select:hover {
      background: #d4ac0d;
    }
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
      gap: 16px;
    }
    .card {
      background: #fff;
      border: 1px solid #eee;
      border-radius: 12px;
      padding: 16px;
      box-shadow: 0 1px 4px rgba(15,15,15,0.05);
      display: flex;
      flex-direction: column;
      height: 100%;
      transition: box-shadow 0.3s ease;
    }
    .card:hover {
      box-shadow: 0 4px 12px rgba(15,15,15,0.12);
    }
    .img {
      background: #fafafa;
      border-radius: 8px;
      height: 160px;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
    }
    .img img {
      max-width: 100%;
      max-height: 100%;
      object-fit: contain;
    }
    .meta {
      margin-top: 12px;
      flex: 1;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }
    .title {
      font-weight: 700;
      font-size: 18px;
      line-height: 1.3;
      margin-bottom: 6px;
      color: #4a2e18;
    }
    .sub {
      font-size: 14px;
      color: var(--muted);
      margin-top: 6px;
      flex-grow: 0;
    }
    .price {
      margin-top: 8px;
      font-weight: 700;
      color: var(--accent);
      font-size: 18px;
    }
    .actions {
      display: flex;
      gap: 10px;
      margin-top: 16px;
      flex-wrap: wrap;
    }
    .btn {
      flex: 1;
      padding: 10px;
      border-radius: 8px;
      border: 0;
      cursor: pointer;
      text-align: center;
      text-decoration: none;
      font-weight: 700;
      font-size: 16px;
      display: inline-block;
      user-select: none;
      transition: background-color 0.3s ease;
      min-width: 120px;
    }
    .btn.buy {
      background: var(--accent);
      color: #fff;
    }
    .btn.buy:hover {
      background: #d4ac0d;
    }
    .btn.line {
      background: #00b900;
      color: #fff;
    }
    .btn.line:hover {
      background: #008f00;
    }
    .btn.sold {
      background: #ccc;
      color: #fff;
      cursor: default;
    }
    footer {
      padding: 24px 16px;
      margin-top: 40px;
      border-top: 1px solid #eee;
      text-align: center;
      font-size: 15px;
      color: var(--muted);
      line-height: 1.5;
    }
    .note {
      font-size: 14px;
      color: var(--muted);
      margin-bottom: 8px;
    }

    /* Responsive */
    @media (max-width: 900px) {
      .grid {
        grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
      }
      h1 {
        font-size: 20px;
      }
      .title {
        font-size: 16px;
      }
      .price {
        font-size: 16px;
      }
      .btn {
        font-size: 14px;
        min-width: 100px;
        padding: 8px;
      }
    }
    @media (max-width: 600px) {
      header {
        padding: 16px 12px;
      }
      nav a {
        min-width: 80px;
        font-size: 13px;
        padding: 6px 10px;
      }
      h1 {
        font-size: 18px;
      }
      .intro {
        font-size: 14px;
        margin-bottom: 12px;
      }
      .controls {
        flex-direction: column;
        gap: 12px;
      }
      .search, .select, button.select {
        width: 100%;
        min-width: auto;
        font-size: 16px;
        padding: 12px 14px;
      }
      .grid {
        grid-template-columns: 1fr;
        gap: 20px;
      }
      .card {
        padding: 14px;
      }
      .img {
        height: 180px;
      }
      .title {
        font-size: 18px;
      }
      .price {
        font-size: 18px;
      }
      .btn {
        font-size: 16px;
        min-width: 100%;
        padding: 12px 0;
      }
      footer {
        font-size: 14px;
        padding: 20px 12px;
      }
    }
  </style>
</head>

<body>
  <header>
    <div class="container">
      <h1>นิวเด็กหอพระเครื่อง — เเบ่งปันพระเครื่อง (สินค้าทั้งหมด)</h1>
      <div class="intro">หน้าที่นี้แสดงรายการวัตถุมงคลทั้งหมด — สามารถค้นหาและกรองได้</div>
      <nav>
        <a href="index.html">หน้าแรก</a>
        <a href="new2.html">วัตถุมงคล</a>
        <a href="new3.html">ติดต่อเรา</a>
        <a href="new4.html">เครดิต</a>
        <a href="new5.html">สุ่มวัตถุมงคล</a>
        <a href="new6.html">ประวัติหลวงพ่อกวยเเละเกจิ</a>
        <a href="new7.html">สถิติการเข้าชมเว็บพระเครื่อง</a>
        <a href="new8.html">วัตถุมงคลโปรโมชั่นวันเเม่ วันที09.08-12.08</a>
      </nav>
    </div>
  </header>

  <main class="container">
    <div class="controls">
      <input id="search" class="search" placeholder="ค้นหาชื่อพระ หรือคำอธิบาย" autocomplete="off" />
      <select id="filter" class="select" aria-label="กรองสถานะ">
        <option value="all">แสดงทั้งหมด</option>
        <option value="available">พร้อมบูชา</option>
        <option value="sold">ขายแล้ว</option>
      </select>
      <button id="reset" class="select" type="button">รีเซ็ต</button>
    </div>

    <section id="list" class="grid" aria-live="polite" aria-label="รายการวัตถุมงคล"></section>
  </main>

  <footer>
    <div class="container">
      <div class="note">
        ติดต่อสั่งซื้อ: <strong>Line ID:</strong> 
        <a href="https://line.me/ti/p/ejrDqUT205" class="line-btn" target="_blank" rel="noopener noreferrer">สอบถามรายละเอียดเพิ่มเติม LINE</a>
      </div>
      © 2025 นิวเด็กหอพระเครื่อง | พลังศรัทธา สะสมคุณค่า
    </div>
  </footer>

  <script>
    const items = [
      {
        id:1,
        name:'ราหูอมจันทร์/กะลาตาเดียว/หลวงปู่นะวัดหนองบัวยุคต้นก่อน2550 (โปรวันเเม่)<p><s>ปกติ: 1000 บาท</s></p>',
        year:2550,
        price:'700',
        status:'available',
        img: 'https://lh5.googleusercontent.com/d/135pcuJBa98km6cpLOPxUhWyozXg1sknI',
        desc:'หายาก'
      },
      {
        id:2,
        name:'เหรียญหลวงพ่อวิชัย วัดหัวเด่น รุ่นเสมาสร้างบารมี ปี2568(โปรวันเเม่)<p><s>ปกติ: 400 บาท</s></p>',
        year:2568,
        price:'399',
        status:'available',
        img:'https://lh5.googleusercontent.com/d/13PmW4UD9dG7-LNVxztE0qENS4-0d0h5c',
        desc:'สร้าง168องค์'
      },
      {
        id:3,
        name:'นกคุ้มเขาควาย หลวงพ่อกวยปี68 (โปรวันเเม่)<p><s>ปกติ: 300 บาท</s></p>',
        year:2568,
        price:'250',
        status:'available',
        img:'https://lh5.googleusercontent.com/d/13dp3r68yXjn1dRDOcZbHQn5sL1bDnGnb',
        desc:'นกคุ้มกันภัย'
      },
      {
        id:4,
        name:'พระผงนางกวักโภคทรัพย์หลวงพ่อวิชัยวัดหัวเด่นปี2567(โปรวันเเม่) <p><s>ปกติ: 200 บาท</s></p>',
        year:2567,
        price:'150',
        status:'available',
        img:'https://lh5.googleusercontent.com/d/1324wBLElc9sGq2Qt_nveR-mEyrkOdR4r',
        desc:'เนื้อผงเก่าแท้'
      },
      {
        id:5,
        name:'ตัวพ.พานหลวงพ่อวิชัยวัดหัวเด่นปี 2568(โปรวันเเม่)<p><s>ปกติ: 700 บาท</s></p>',
        year:2568,
        price:'600',
        status:'available',
        img:'https://lh5.googleusercontent.com/d/131S6ljLn56kNdGyGW5Cu8hK6Xam9mlCt',
        desc:'สายขาว'
      },
      {
        id:6,
        name:'พระกันผีมารวิชัยหลวงพ่อกวย62 รันนัมเบอร์ เลข8(โปรวันเเม่)<p><s>ปกติ: 400 บาท</s></p>',
        year:2562,
        price:'300',
        status:'available',
        img:'https://lh5.googleusercontent.com/d/14AGmfZBfjgYu9IXV6M0YZ-K3FuEK5Vf7',
        desc:'กันผี'
      },
      {
        id:7,
        name:'เหรียญหลวงพ่อกวยวัดเดิมบางปี67 (โปรวันเเม่)<p><s>ปกติ: 200 บาท</s></p>',
        year:2567,
        price:'111',
        status:'available',
        img:'https://lh5.googleusercontent.com/d/14GMOESFG-42-Rg3J7AiRDVk1mfA2klNN',
        desc:'หายาก'
      },
    ];

    const listEl = document.getElementById('list');
    const searchEl = document.getElementById('search');
    const filterEl = document.getElementById('filter');
    const resetEl = document.getElementById('reset');

    function render(data) {
      listEl.innerHTML = '';
      if(data.length === 0){
        listEl.innerHTML = '<div class="note">ไม่พบสินค้า</div>';
        return;
      }
      data.forEach(it => {
        const el = document.createElement('div');
        el.className = 'card';
        el.innerHTML = `
          <div class="img"><img src="${it.img}" alt="รูป ${it.name.replace(/<[^>]*>/g, '')}"></div>
          <div class="meta">
            <div class="title">${it.name}</div>
            <div class="sub">พ.ศ. ${it.year} • ${it.desc}</div>
            <div class="price">฿ ${it.price}</div>
            <div class="sub">สถานะ: ${it.status==='available'?'พร้อมบูชา':'ขายแล้ว'}</div>
          </div>
          <div class="actions">
            ${it.status==='available' 
              ? `<a href="https://line.me/ti/p/ejrDqUT205" class="btn buy" target="_blank" rel="noopener noreferrer">สั่งซื้อ</a>` 
              : `<span class="btn sold">ขายแล้ว</span>`
            }
            <a href="https://line.me/ti/p/ejrDqUT205" class="btn line" target="_blank" rel="noopener noreferrer">แอดไลน์</a>
          </div>
        `;
        listEl.appendChild(el);
      });
    }

    function applyFilters(){
      const q = searchEl.value.toLowerCase();
      const f = filterEl.value;
      let filtered = items.filter(it => {
        const nameText = it.name.replace(/<[^>]*>/g, '').toLowerCase();
        const descText = it.desc.toLowerCase();
        const matchQ = nameText.includes(q) || descText.includes(q);
        const matchF = f==='all' || it.status===f;
        return matchQ && matchF;
      });
      render(filtered);
    }

    searchEl.addEventListener('input', applyFilters);
    filterEl.addEventListener('change', applyFilters);
    resetEl.addEventListener('click', ()=>{
      searchEl.value='';
      filterEl.value='all';
      applyFilters();
    });

    // เริ่มต้นแสดงรายการทั้งหมด
    render(items);
  </script>
</body>
</html>
