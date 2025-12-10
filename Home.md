<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Rừng Tràm Mỹ Phước - Sóc Trăng</title>

<style>
:root{
--accent:#7ec384;
--muted:#bfc8bf;
--panel: rgba(0,0,0,0.55);
--glass: rgba(255,255,255,0.03);
}

body {
    height:100%;
    margin:0;
    font-family:"Segoe UI",Roboto,Arial,sans-serif;
    background:#fff; /* nền trắng mặc định */
    color:#000;
}

.bg{
    position:fixed;
    inset:0;
    background-image:url('https://sf-static.upanhlaylink.com/img/image_2025120223246802cd78bea7f8ed5ffd29aaffb7.jpg');
    background-size:cover;
    background-position:center;
    filter:saturate(0.9) contrast(0.9) brightness(0.35);
    z-index:-2;
}
.veil{
    position:fixed;
    inset:0;
    background:
        radial-gradient(circle at 10% 10%,rgba(255,255,255,0.02),transparent 8%),
        radial-gradient(circle at 90% 80%,rgba(255,255,255,0.02),transparent 6%),
        linear-gradient(180deg,rgba(3,10,8,0.25),rgba(0,0,0,0.55));
    z-index:-1;
}

header{
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding:18px 36px;
    background:linear-gradient(180deg,rgba(0,0,0,0.45),rgba(0,0,0,0.2));
    border-bottom:1px solid rgba(255,255,255,0.05);
    backdrop-filter:blur(4px);
    position:sticky;
    top:0;
    z-index:10;
    color:#fff;
}
.logo{display:flex;align-items:center;gap:12px;font-weight:700;font-size:20px;color:var(--accent);}
.logo .icon{
    width:44px;height:44px;border-radius:8px;
    background:linear-gradient(135deg,#15532d,#48a66d);
    display:flex;align-items:center;justify-content:center;font-size:20px;
    box-shadow:0 4px 18px rgba(11,30,14,0.5);
}
nav a{
    margin-left:18px;color:#fff;text-decoration:none;font-weight:700;
}
nav a:hover{text-decoration:underline;opacity:0.95;}

.main{
    max-width:1100px;
    margin:44px auto;
    padding:28px;
    display: none; 
    gap:36px;
}

#home.active-section{
    display: flex;
    color:#fff;
}
.main:not(#home).active-section{
    display: block;
}

.left{
    width:55%;
    background:linear-gradient(180deg,rgba(255,255,255,0.03),rgba(0,0,0,0.06));
    padding:34px;border-radius:14px;
    border:1px solid rgba(255,255,255,0.06);
    color:#fff;
}
.right{
    width:40%;
    display:flex;flex-direction:column;gap:20px;
}

h1{font-size:30px;margin:0 0 12px 0;line-height:1.05;color:#e8f7ea}
.lead{font-size:17px;color:var(--muted);font-style:italic;margin-bottom:18px}
.cta{
    display:inline-block;margin-top:12px;padding:12px 22px;border-radius:8px;
    background:#fff;color:#07321c;font-weight:800;text-decoration:none;
    box-shadow:0 6px 18px rgba(15,50,30,0.25);
}

.card{
    background:var(--panel);padding:18px;border-radius:12px;
    border:1px solid rgba(255,255,255,0.04);
    color:#fff;
}
.card h3{margin:0 0 8px 0;color:var(--accent)}
.card p{margin:0;color:var(--muted);font-style:italic}

.gallery{
    margin-top:26px;display:flex;gap:12px;flex-wrap:wrap;
}
.gallery img{
    width:calc(33.333% - 8px);height:120px;object-fit:cover;
    border-radius:10px;border:1px solid rgba(255,255,255,0.06);
    box-shadow:0 8px 20px rgba(0,0,0,0.45);
    transition:transform .18s;
}
.gallery img:hover{transform:scale(1.04)}

footer{
    max-width:1100px;margin:28px auto;padding:22px;
    text-align:center;font-style:italic;color:#666;
}

@media (max-width:900px){
    .main.active-section{flex-direction:column;padding:18px} 
    .left,.right{width:100%}
    .gallery img{width:calc(50% - 8px);height:140px}
    header{padding:12px 18px}
}
@media (max-width:460px){
    h1{font-size:22px}
    .gallery img{width:100%;height:200px}
}

#about,
#history,
#gallery {
    background:#fff !important;
    color:#000 !important;
    width:100%;
    position:relative;
    z-index:5;
    padding-top:40px;
    padding-bottom:40px;
}

#about::before,
#history::before,
#gallery::before,
#experience::before,
#contact::before {
    content:none !important;
}

#home {
    background:transparent !important;
    position:relative;
    z-index:5;
}
#home * { position:relative; z-index:5; }

.footer-container {
  display: flex;
  align-items: flex-start;
}

.left-block {
  text-align: left;
  margin-left: 100px;
}

.right-block {
  text-align: left;        
  margin-left: 400px;      
}

</style>
</head>

<body>

<div class="bg"></div>
<div class="veil"></div>
 
<header>
<div class="logo">
<div class="icon">🌿</div>
<div>
 
<div style="font-size:14px;opacity:0.9">Rừng Tràm</div>
<div style="font-size:12px;margin-top:-4px;color:var(--muted)">Mỹ Phước · Cần Thơ</div>
</div>
</div>
 
<nav>
        <a href="#" onclick="show('home')">🏠 Trang chủ</a>
        <a href="#" onclick="show('about')">ℹ️ Giới thiệu</a>
        <a href="#" onclick="show('history')">📜 Lịch sử</a>
        <a href="#" onclick="show('gallery')">📷 Hình ảnh</a>
        <a href="#" onclick="show('experience')">🛶 Trải nghiệm</a>
        <a href="#" onclick="show('contact')">📞 Liên hệ</a>
    </nav>
</header>
 
<section id="home" class="main active-section">
<div class="left">
<h1>Rừng Tràm Mỹ Phước — Vùng đất xanh, khí trời miền Tây</h1>
<div class="lead">
Rừng tràm Mỹ Phước là hệ sinh thái ngập 
 
nước đặc trưng vùng Đồng bằng Sông Cửu Long.
</div>
<p style="color:var(--muted);font-size:16px;line-height:1.6;font-style:italic;">
Nơi giao hòa giữa rừng và kênh rạch, lưu giữ đa dạng sinh học và là điểm du lịch sinh thái lý tưởng.
</p>
 
<a class="cta" href="#">Tìm hiểu thêm</a>
 
<div class="gallery">
<img src="https://sf-static.upanhlaylink.com/img/image_20251206964dbd2db068023b1560c6d1020cc621.jpg">
<img src="https://sf-static.upanhlaylink.com/img/image_20251206a8effe6aa3af788883b89b4954cb304d.jpg">
<img src="https://sf-static.upanhlaylink.com/img/image_2025120602952b48d0695bf25474a18d2f5f639b.jpg">
<img src="https://sf-static.upanhlaylink.com/img/image_20251206fc4076f5b73c5124809619726a523f5f.jpg">
<img src="https://sf-static.upanhlaylink.com/img/image_2025120687fee9f2f4ba9434bc0b61c4e05be644.jpg">
<img src="https://sf-static.upanhlaylink.com/img/image_20251206907708434f3b34bdd77a69b8d4a4aaa5.jpg">
</div>
</div>
 
<aside class="right">
<div class="card">
<h3>🕒 Thời gian hoạt động</h3>
<p>07:00 – 17:00</p>
</div>
 
<div class="card">
<h3>📍 Vị trí</h3>
<p>Xã Mỹ Phước, Thành phố Cần Thơ</p>
</div>
 
<div class="card">
<h3>🚣 Hoạt động</h3>
 
<p>Chèo xuồng, đi cầu gỗ, ngắm cảnh.</p>
</div>
 
<div class="card">
<h3>📞 Liên hệ</h3>
<p>Email: info@rungtram.vn</p>
</div>
</aside>
</section>

<section id="about" class="main">
  <h1><span style="color:black">Giới thiệu</span></h1>
  <p>Căn cứ Tỉnh ủy Sóc Trăng, hay còn gọi là Rừng tràm Mỹ Phước, là một di tích lịch sử cách mạng quốc gia tại xã Mỹ Phước, huyện Mỹ Tú, tỉnh Sóc Trăng (nay là xã Mỹ Phước, thành phố Cần Thơ). Khu căn cứ này được xây dựng từ thời kháng chiến chống Pháp, là nơi trú ẩn quan trọng và căn cứ hoạt động của Tỉnh ủy trong cuộc đấu tranh chống Pháp và Mỹ. Hiện nay, nơi đây đã trở thành địa điểm tham quan, giáo dục truyền thống và du lịch sinh thái.<br>

  Căn cứ Tỉnh ủy Sóc Trăng (Rừng tràm Mỹ Phước) là di tích lịch sử cách mạng cấp quốc gia, tọa lạc tại xã Mỹ Phước, huyện Mỹ Tú, tỉnh Sóc Trăng. Được hình thành từ thời kháng chiến chống thực dân Pháp, khu căn cứ giữ vai trò quan trọng trong chiến lược đấu tranh giải phóng dân tộc, là nơi che chở an toàn và địa điểm hoạt động chủ đạo của Tỉnh ủy trong hai cuộc kháng chiến chống Pháp và chống Mỹ.<br>
  </p>

  <div style="margin-top:18px; text-align:center;">
    <img src="https://sf-static.upanhlaylink.com/img/image_20251206a6214fd973b6fd0d8568d66892dfefb4.jpg"
         style="width: 400px; height:225px; object-fit:cover; display:block; margin:0 auto;" alt="gioithieu">
  </div>
  <p>
  Ngày nay, căn cứ không chỉ là chứng tích hào hùng của lịch sử cách mạng mà còn trở thành điểm đến ý nghĩa trong việc giáo dục truyền thống cho thế hệ trẻ. Bên cạnh đó, nơi đây còn hấp dẫn du khách bởi giá trị cảnh quan tự nhiên, phát triển theo hướng tham quan kết hợp du lịch sinh thái.<br>
  Vị trí: Nằm giữa hệ sinh thái rừng tràm rộng lớn thuộc xã Mỹ Phước, huyện Mỹ Tú, tỉnh Sóc Trăng (nay là xã Mỹ Phước, thành phố Cần Thơ).<br>

  Quy mô: Khu di tích có diện tích khoảng 21 ha, nằm trong khu rừng tràm Mỹ Phước với tổng diện tích hơn 28.000 ha.<br>
  Địa hình: Khu vực được bao quanh bởi mạng lưới sông ngòi dày đặc cùng thảm thực vật rậm rạp, tạo nên lợi thế chiến lược quan trọng trong chiến tranh, vừa đảm bảo an toàn vừa thuận tiện cho hoạt động cách mạng bí mật.<br>

  Cảnh quan: Hệ rừng tràm xanh mướt quanh năm, không khí trong lành, góp phần hình thành môi trường sinh thái đặc trưng của vùng đất Nam Bộ.<br>
  </p>
  <p>
  Du khách có thể di chuyển bằng xuồng ba lá giữa những hàng tràm, cảm nhận sự mát lạnh của gió rừng và vẻ đẹp yên bình đậm chất miền Tây.
  </p>
  <p>
  Đây không chỉ là điểm tham quan mà còn đóng vai trò quan trọng trong việc bảo tồn hệ sinh thái địa phương.
  </p>
  <div style="margin-top:18px; text-align:center;">
    <img src="https://sf-static.upanhlaylink.com/img/image_202512063f433ef188a672f99f24624388d25b63.jpg"
         style="width: 400px; height:225px; object-fit:cover; display:block; margin:0 auto;" alt="gioithieu2">
  </div>
</section>

<section id="history" class="main" 
  style="
    max-width: 900px;
    margin: auto;
    padding: 35px;
    background: rgba(247,241,227,0.92);
    border-radius: 12px;
    box-shadow: 0 0 20px rgba(0,0,0,0.15);
    border: 1px solid #cebda7;
    font-size: 17px;
    line-height: 1.8;
    color: #3b2f23;
    font-family: 'Times New Roman', serif;
  ">

  <h1 style="
    text-align:center; 
    margin-bottom:25px; 
    font-size:36px; 
    color:#5a4633; 
    font-weight:700; 
    letter-spacing: 2px;
    text-transform: uppercase;
  ">
    Lịch sử
  </h1>
  <div style="text-align:center; margin-bottom:15px;">
    <img src="https://sf-static.upanhlaylink.com/img/image_20251207743af0f4224235b3685a4f11de4bd0d4.jpg" class="history-img" alt="tulieu1" style="border-radius: 12px;">
    <p style="font-size:14px; color:#6a5c4a; font-style:Times New Roman; margin-top:8px;">
      Hình tư liệu Rừng Tràm Mỹ Phước
    </p>
  </div>

  <p>
  Trong những năm tháng kháng chiến chống ngoại xâm, đặc biệt sau Cách mạng tháng Tám (1945), khi thực dân Pháp quay lại xâm lược nước ta lần thứ hai, Đảng bộ và nhân dân Sóc Trăng cùng cả nước bước vào cuộc chiến đấu đầy cam go, thử thách. Trước thế giặc mạnh, lực lượng cách mạng tạm thời rút về những vùng nông thôn hẻo lánh, địa hình hiểm trở, lấy đó làm chỗ dựa để củng cố lực lượng và xây dựng thế trận kháng chiến lâu dài.<br><br>

  Trong bối cảnh ấy, Tỉnh ủy Sóc Trăng đã chọn rừng tràm Mỹ Phước (xã Mỹ Phước, huyện Mỹ Tú) làm một trong những căn cứ địa chiến lược của tỉnh. Nơi đây có địa thế rừng rậm, kênh rạch chằng chịt, thuận lợi cho việc ngụy trang, che giấu lực lượng từ cơ quan lãnh đạo đến các đơn vị vũ trang; đồng thời dễ dàng triển khai phòng thủ, thiết lập thế trận tiến công, phù hợp cho việc phát triển chiến tranh du kích.
  </p>

  <div style="text-align:center; margin: 30px 0;">
    <img src="https://sf-static.upanhlaylink.com/img/image_202512071cc75e0d4778753295d874d2dfd89822.jpg" 
     style="width: 600px; max-width: 100%; height: auto; display: block; margin: 0 auto; border-radius: 12px"
     class="history-img" alt="tulieu2">
  </div>

  <p>
  Quá trình hình thành và phát triển Căn cứ Rừng Tràm Mỹ Phước gắn liền với dấu ấn lịch sử của Tỉnh ủy Sóc Trăng trong thời kỳ kháng chiến. Từ tháng 09/1947, khu rừng tràm này đã được Bộ đội Giải phóng miền Nam chọn làm nơi ẩn nấp an toàn, che chở cho nhiều hoạt động bí mật. Đến 01/1968, căn cứ chính của Đảng bộ tỉnh Sóc Trăng được di chuyển từ xã Gia Hòa về khu vực này, đánh dấu bước mở rộng và củng cố chiến lược quan trọng. Khu căn cứ có quy mô rộng hơn 100 ha, bao gồm hệ thống cơ sở vật chất đa dạng như hội trường, hầm trú ẩn, nhà ở, trạm quân y, điện đài liên lạc, tạo thành một “lá chắn thép” giữa lòng rừng.
  </p>

  <p>
  Sau chiến tranh, tình hình hiện tại của khu căn cứ ngày càng được chú trọng bảo tồn. Ngày 11/06/1992, di tích được Bộ Văn hóa, Thể thao và Du lịch công nhận là di tích lịch sử cách mạng cấp quốc gia, khẳng định giá trị trường tồn của nó đối với lịch sử dân tộc.<br><br>

  Từ năm 1994, Ủy ban Nhân dân tỉnh Sóc Trăng đã triển khai kế hoạch phục chế, tôn tạo, đầu tư khôi phục cảnh quan, các hạng mục kiến trúc nhằm phục vụ công tác giáo dục truyền thống. Nhờ đó, khu di tích hiện nay đã trở thành điểm đến du lịch “về nguồn” đầy ý nghĩa.
  </p>
  <div style="text-align:center; margin: 30px 0;">
    <img src="https://sf-static.upanhlaylink.com/img/image_20251207f12d68224051528d39e49925489d79c2.jpg"
    style="border-radius: 12px;"
    class="history-img" alt="hiennay" >
    <p style="font-size:14px; color:#6a5c4a; font-style:italic; margin-top:8px;">
      Khu căn cứ ngày nay – điểm đến giáo dục truyền thống
    </p>
  </div>

  <p>
  Khu căn cứ Tỉnh ủy Sóc Trăng (rừng tràm Mỹ Phước) từ lâu đã trở thành biểu tượng thiêng liêng trong lòng người dân địa phương. Không chỉ là địa điểm ghi dấu những năm tháng lịch sử hào hùng, nơi đây còn được xem như chiếc nôi nuôi dưỡng tinh thần cách mạng, nơi thể hiện sự bền lòng, son sắt và trung kiên của những con người mộc mạc, chân chất. Tại đền tưởng niệm, hơn 14.000 liệt sĩ được khắc tên, nhắc nhớ đến những chiến sĩ đã hy sinh vì độc lập của Tổ quốc.<br><br>

  Ngày nay, truyền thống yêu nước và tinh thần đoàn kết vẫn được người dân xã Mỹ Phước và tỉnh Sóc Trăng gìn giữ. Vùng căn cứ năm xưa từng chìm trong khói lửa, nay trở thành vùng nông thôn mới năng động, trù phú, là niềm tự hào của mọi người dân nơi đây.
  </p>

</section>


<section id="gallery" class="main">
<h1 style="text-align:center;">
    <span style="color:black">Bộ sưu tập hình ảnh</span>
</h1>
<div style="margin-top:18px; text-align:center;">
    <img src="https://sf-static.upanhlaylink.com/img/image_202512061b97bd7941df8801473c2801e1145cf3.jpg"
         style="width:500px; height:400px; object-fit:cover; display:block; margin:0 auto;">
    <p>Hình ảnh các đồng chí lãnh đạo Tỉnh ủy Sóc Trăng thời kỳ kháng chiến chống Mỹ. (cre: congly.vn)</p>
</div>
<div style="margin-top:18px; text-align:center;">
    <div style="
        display: grid;
        grid-template-columns: repeat(2, 1fr);
        gap: 10px;
        justify-content: center;
        max-width: 500px;
        margin: 0 auto;
    ">
        <img src="https://sf-static.upanhlaylink.com/img/image_20251206d4f2415d9805a1c8507bf40ddff48e9c.jpg" style="width:100%; height:auto;">
        <img src="https://sf-static.upanhlaylink.com/img/image_20251206082bb01b22f21107bfabdeb1b24ff16d.jpg" style="width:100%; height:auto;">
        <img src="https://sf-static.upanhlaylink.com/img/image_20251206f99d09d08a8f3d881e24a6ba2c951ee9.jpg" style="width:100%; height:auto;">
        <img src="https://sf-static.upanhlaylink.com/img/image_20251206bec24d50c0667d284370bb85cecbd823.jpg" style="width:100%; height:auto;">
    </div>
    <p style="margin-top:10px; text-align:center;">
        Hình ảnh và một số hiện vật (cre: congly.vn)
    </p>
</div>
</section>

<section id="experience" class="main">
  <h1><span style="color:white">Trải nghiệm</span></h1>
<div class="exp-grid">
  <div class="exp-wrapper" style="display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 20px; margin-top: 20px;">

    <div class="exp-card" style="background: #000; padding: 18px; border-radius: 12px; box-shadow: 0 3px 10px rgba(0,0,0,0.08);">
      <div class="exp-img" style="width: 100%; height: 160px; border-radius: 10px; overflow: hidden; margin-bottom: 12px;">
        <img src="https://sf-static.upanhlaylink.com/img/image_202512079e836087b2eb332683ae60276fac55c6.jpg" style="width:100%; height:100%; object-fit:cover;">
      </div>
      <p style="font-size: 15px; color: #99cc66;">🚣 <b>Chèo xuồng giữa rừng tràm</b>
      <br><span style="font-size: 14px;color:white"><i>Khám phá những con kênh nhỏ len lỏi giữa rừng tràm bạt ngàn.</i></span></p>
    </div>

    <div class="exp-card" style="background: #000; padding: 18px; border-radius: 12px; box-shadow: 0 3px 10px rgba(0,0,0,0.08);">
      <div class="exp-img" style="width: 100%; height: 160px; border-radius: 10px; overflow: hidden; margin-bottom: 12px;">
        <img src="https://sf-static.upanhlaylink.com/img/image_202512071cc7fe4dc5f8664e67d85f1edd65d756.jpg" style="width:100%; height:100%; object-fit:cover;">
      </div>
      <p style="font-size: 15px; color: #99cc66;">🪵 <b>Đi cầu gỗ</b>
      <br><span style="font-size: 14px;color:white"><i>Lối đi bằng gỗ xuyên rừng cực đẹp, dễ check-in.</i></span></p>
    </div>

    <div class="exp-card" style="background: #000; padding: 18px; border-radius: 12px; box-shadow: 0 3px 10px rgba(0,0,0,0.08);">
      <div class="exp-img" style="width: 100%; height: 160px; border-radius: 10px; overflow: hidden; margin-bottom: 12px;">
         <img src="https://sf-static.upanhlaylink.com/img/image_20251207a66c33f0dc1269199ff1902a0b9a6a09.jpg" style="width:100%; height:100%; object-fit:cover;">
      </div>
      <p style="font-size: 15px; color: #99cc66;"><b>📸 Chụp ảnh nghệ thuật</b>
      <br><span style="font-size: 14px;color:white"><i>Ánh sáng xuyên qua tán rừng tràm rất đẹp để chụp ảnh.</i></span></p>
    </div>

  </div>
</div>
</section>



<section id="contact" class="main">
<h1><span style="color:white">Liên hệ</span></h1>
<div style="max-width:700px;color:var(--muted);font-size:16px;line-height:1.6;">
<p><strong>📍 Địa chỉ:</strong> Xã Mỹ Phước, Thành phố Cần Thơ </p>
<p><strong>📞 Điện thoại:</strong> 0123 456 789</p>
<p><strong>✉️ Email:</strong> info@rungtram.vn</p>
<p><strong>🌐 Fanpage:</strong> facebook.com/rungtrammpp</p>
<p style="margin-top:12px;">
Nếu bạn muốn đặt tour hoặc tìm hiểu thêm thông tin, hãy liên hệ qua email hoặc fanpage để được hỗ trợ.
</p>
</div>
</section>

<footer id="page-footer" style="padding:20px;">
  <div class="footer-container">

    <div class="left-block">
      <p>Dương Gia Bảo Nguyên<br>
      Trần Kim Thảo Ngân<br>
      Nguyễn Lê Mẫn Nghi<br>
      Phan Nguyễn Tường Vy<br>
      Nguyễn Thị Bích Tuyền<br>
      Lớp 12A2 – Trường THPT Hoàng Diệu</p>
    </div>

    <div class="right-block">
      <p>Liên hệ: +84948758276</p>
      <p>Gmail: nd03711@gmail.com</p>
      <p>© 2025 – designed by A2-er</p>
    </div>

  </div>

  <p style="text-align:center; margin-top:20px;">
    Trang web đang được xây dựng và có tham khảo nhiều nguồn.  
    Mọi thắc mắc vui lòng liên hệ qua gmail, chúc bạn đọc vui vẻ, xin cảm ơn!
  </p>
</footer>


<script>
function show(id){
    document.querySelectorAll('.main').forEach(s => s.classList.remove('active-section'));
    document.getElementById(id).classList.add('active-section');
    
    const footer = document.getElementById("page-footer");

   if(id === "home" || id === "experience" || id === "contact"){
    document.querySelector(".bg").style.display = "block";
    document.querySelector(".veil").style.display = "block";
    footer.style.background = "rgba(0,0,0,0.3)";
    footer.style.color = "#fff";
} else {
    document.querySelector(".bg").style.display = "none";
    document.querySelector(".veil").style.display = "none";
    footer.style.background = "rgba(255,255,255,0.3)";
    footer.style.color = "#000";
}
}
</script>

<div id="authModal" style="position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(0,0,0,0.8);z-index:1000;display:none;justify-content:center;align-items:center;">
  <div style="background:linear-gradient(135deg,rgba(120,195,132,0.95),rgba(0,0,0,0.9));padding:30px;border-radius:16px;max-width:400px;width:90%;backdrop-filter:blur(10px);border:1px solid var(--accent);">
    <div style="display:flex;gap:10px;margin-bottom:20px;">
      <button id="tabDangNhap" style="flex:1;padding:12px;background:var(--accent);color:#07321c;font-weight:700;border:none;border-radius:8px;cursor:pointer;"> Đăng nhập</button>
      <button id="tabDangKy" style="flex:1;padding:12px;background:rgba(255,255,255,0.1);color:#fff;font-weight:700;border:none;border-radius:8px;cursor:pointer;"> Đăng ký</button>
    </div>

    <form id="formDangNhap" style="display:block;">
      <div style="margin-bottom:15px;">
        <label style="display:block;margin-bottom:5px;color:var(--accent);"> Email</label>
        <input id="emailDN" type="email" required style="width:100%;padding:12px;border-radius:8px;border:1px solid rgba(255,255,255,0.3);background:rgba(255,255,255,0.1);color:#fff;box-sizing:border-box;font-size:16px;" placeholder="Nhập email của bạn">
      </div>
      <div style="margin-bottom:20px;">
        <label style="display:block;margin-bottom:5px;color:var(--accent);"> Mật khẩu</label>
        <div style="position:relative;">
          <input id="passDN" type="password" required style="width:100%;padding:12px;border-radius:8px;border:1px solid rgba(255,255,255,0.3);background:rgba(255,255,255,0.1);color:#fff;box-sizing:border-box;font-size:16px;" placeholder="Nhập mật khẩu">
          <span id="eyeDN" style="position:absolute;right:12px;top:50%;transform:translateY(-50%);cursor:pointer;color:var(--accent);">👁️</span>
        </div>
      </div>
      <button type="submit" style="width:100%;padding:12px;background:var(--accent);color:#07321c;font-weight:700;border:none;border-radius:8px;cursor:pointer;font-size:16px;"> Đăng nhập ngay</button>
    </form>

    <form id="formDangKy" style="display:none;">
      <div style="margin-bottom:15px;">
        <label style="display:block;margin-bottom:5px;color:var(--accent);"> Email</label>
        <input id="emailDK" type="email" required style="width:100%;padding:12px;border-radius:8px;border:1px solid rgba(255,255,255,0.3);background:rgba(255,255,255,0.1);color:#fff;box-sizing:border-box;font-size:16px;" placeholder="Email của bạn">
      </div>
      <div style="margin-bottom:15px;">
        <label style="display:block;margin-bottom:5px;color:var(--accent);"> Mật khẩu</label>
        <div style="position:relative;">
          <input id="passDK" type="password" required minlength="6" style="width:100%;padding:12px;border-radius:8px;border:1px solid rgba(255,255,255,0.3);background:rgba(255,255,255,0.1);color:#fff;box-sizing:border-box;font-size:16px;" placeholder="Mật khẩu (tối thiểu 6 ký tự)">
          <span id="eyeDK" style="position:absolute;right:12px;top:50%;transform:translateY(-50%);cursor:pointer;color:var(--accent);">👁️</span>
        </div>
      </div>
      <div style="margin-bottom:20px;">
        <label style="display:block;margin-bottom:5px;color:var(--accent);"> Xác nhận mật khẩu</label>
        <div style="position:relative;">
          <input id="passConfirm" type="password" required style="width:100%;padding:12px;border-radius:8px;border:1px solid rgba(255,255,255,0.3);background:rgba(255,255,255,0.1);color:#fff;box-sizing:border-box;font-size:16px;" placeholder="Nhập lại mật khẩu">
        </div>
      </div>
      <button type="submit" style="width:100%;padding:12px;background:var(--accent);color:#07321c;font-weight:700;border:none;border-radius:8px;cursor:pointer;font-size:16px;"> Tạo tài khoản</button>
    </form>

    <div id="thongBao" style="margin-top:15px;padding:10px;border-radius:8px;text-align:center;font-weight:700;display:none;"></div>
    <button id="dongModal" style="width:100%;margin-top:15px;padding:10px;background:rgba(255,255,255,0.1);color:#fff;border:1px solid rgba(255,255,255,0.3);border-radius:8px;cursor:pointer;"> Đóng</button>
  </div>
</div>
<script>
(function() {
  const nav = document.querySelector('nav');
  if (nav && !nav.querySelector('.login-btn')) {
    const btnDangNhap = document.createElement('a');
    btnDangNhap.href = '#';
    btnDangNhap.className = 'login-btn';
    btnDangNhap.innerHTML = '🔐 Đăng nhập';
    btnDangNhap.style.cssText = 'margin-left:18px;color:var(--accent);font-weight:700;text-decoration:none;cursor:pointer;';
    btnDangNhap.addEventListener('click', (e) => {
      e.preventDefault();
      document.getElementById('authModal').style.display = 'flex';
      showDangNhap();
    });
    nav.appendChild(btnDangNhap);
  }

  const modal = document.getElementById('authModal');
  const tabDN = document.getElementById('tabDangNhap');
  const tabDK = document.getElementById('tabDangKy');
  const formDN = document.getElementById('formDangNhap');
  const formDK = document.getElementById('formDangKy');
  const thongBao = document.getElementById('thongBao');
  const dongModal = document.getElementById('dongModal');
  const eyeDN = document.getElementById('eyeDN');
  const eyeDK = document.getElementById('eyeDK');

  function showDangNhap() {
    formDN.style.display = 'block';
    formDK.style.display = 'none';
    tabDN.style.background = 'var(--accent)';
    tabDK.style.background = 'rgba(255,255,255,0.1)';
    thongBao.style.display = 'none';
  }

  function showDangKy() {
    formDN.style.display = 'none';
    formDK.style.display = 'block';
    tabDN.style.background = 'rgba(255,255,255,0.1)';
    tabDK.style.background = 'var(--accent)';
    thongBao.style.display = 'none';
  }

  tabDN.onclick = showDangNhap;
  tabDK.onclick = showDangKy;
  dongModal.onclick = () => modal.style.display = 'none';

  modal.onclick = (e) => { if (e.target === modal) modal.style.display = 'none'; };

  eyeDN.onclick = () => {
    const pass = document.getElementById('passDN');
    pass.type = pass.type === 'password' ? 'text' : 'password';
    eyeDN.textContent = pass.type === 'password' ? '👁️' : '🙈';
  };

  eyeDK.onclick = () => {
    const pass = document.getElementById('passDK');
    pass.type = pass.type === 'password' ? 'text' : 'password';
    eyeDK.textContent = pass.type === 'password' ? '👁️' : '🙈';
  };

  function getUsers() {
    return JSON.parse(localStorage.getItem('usersRungTram') || '{}');
  }

  function saveUsers(users) {
    localStorage.setItem('usersRungTram', JSON.stringify(users));
  }

  function showThongBao(msg, isSuccess = false) {
    thongBao.textContent = msg;
    thongBao.style.display = 'block';
    thongBao.style.background = isSuccess ? 'rgba(120,195,132,0.3)' : 'rgba(255,105,97,0.3)';
    thongBao.style.color = isSuccess ? '#fff' : '#ff6961';
  }

  formDK.onsubmit = (e) => {
    e.preventDefault();
    const email = document.getElementById('emailDK').value.trim().toLowerCase();
    const pass = document.getElementById('passDK').value;
    const confirm = document.getElementById('passConfirm').value;

    if (!email || !pass || !confirm) {
      showThongBao('Vui lòng điền đầy đủ thông tin!');
      return;
    }

    if (pass.length < 6) {
      showThongBao('Mật khẩu phải có ít nhất 6 ký tự!');
      return;
    }

    if (pass !== confirm) {
      showThongBao('Mật khẩu xác nhận không khớp!');
      return;
    }

    const users = getUsers();
    if (users[email]) {
      showThongBao('Email này đã được đăng ký!');
      return;
    }

    users[email] = { pass, name: email.split('@')[0] };
    saveUsers(users);
    showThongBao('🎉 Đăng ký thành công! Bạn có thể đăng nhập ngay.', true);
    formDK.reset();
    showDangNhap();
  };

  formDN.onsubmit = (e) => {
    e.preventDefault();
    const email = document.getElementById('emailDN').value.trim().toLowerCase();
    const pass = document.getElementById('passDN').value;

    const users = getUsers();
    if (!users[email] || users[email].pass !== pass) {
      showThongBao('❌ Email hoặc mật khẩu không đúng!');
      return;
    }

    localStorage.setItem('userLoggedIn', email);
    showThongBao(`🎉 Chào mừng ${users[email].name}! Đăng nhập thành công!`, true);
    
    const loginBtn = document.querySelector('.login-btn');
    if (loginBtn) {
      loginBtn.innerHTML = `👋 ${users[email].name}`;
      loginBtn.style.color = '#4caf50';
      loginBtn.onclick = (e) => {
        e.preventDefault();
        localStorage.removeItem('userLoggedIn');
        location.reload();
      };
    }
    
    setTimeout(() => modal.style.display = 'none', 1500);
  };

  const userLoggedIn = localStorage.getItem('userLoggedIn');
  if (userLoggedIn) {
    const users = getUsers();
    const loginBtn = document.querySelector('.login-btn');
    if (loginBtn && users[userLoggedIn]) {
      loginBtn.innerHTML = `👋 ${users[userLoggedIn].name}`;
      loginBtn.style.color = '#4caf50';
      loginBtn.onclick = (e) => {
        e.preventDefault();
        if (confirm('Bạn có muốn đăng xuất?')) {
          localStorage.removeItem('userLoggedIn');
          location.reload();
        }
      };
    }
  }
})();
</script>

</body>
</html>

