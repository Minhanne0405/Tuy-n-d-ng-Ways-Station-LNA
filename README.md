<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Ứng Tuyển Ways Station</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0; padding: 0;
      background-color: #f8f9fa;
    }
    header {
      background-color: #0d6efd;
      color: white;
      padding: 20px;
      text-align: center;
    }
    section {
      max-width: 800px;
      margin: 30px auto;
      background: white;
      padding: 30px;
      border-radius: 10px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }
    h2 {
      color: #0d6efd;
    }
    ul {
      padding-left: 20px;
    }
    form input, form select, form textarea {
      width: 100%;
      margin: 10px 0;
      padding: 10px;
      border-radius: 5px;
      border: 1px solid #ccc;
    }
    form button {
      background-color: #0d6efd;
      color: white;
      padding: 10px 20px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }
    footer {
      background: #e9ecef;
      text-align: center;
      padding: 20px;
      margin-top: 40px;
    }
    .success-message {
      background-color: #d4edda;
      padding: 15px;
      border-left: 5px solid #28a745;
      margin-top: 20px;
      border-radius: 5px;
      color: #155724;
    }
  </style>
</head>
<body>

<header>
  <h1>Ứng Tuyển Ways Station</h1>
  <p>Chào mừng bạn đến với trang tuyển dụng chính thức!</p>
</header>

<section>
  <h2>Giới thiệu</h2>
  <p>Ways Station LNA là mô hình được phát triển bởi một cựu nhân viên với mong muốn tạo ra một môi trường làm việc thân thiện, chuyên nghiệp và phát triển bền vững.</p>
</section>

<section>
  <h2>Vị trí tuyển dụng</h2>
  <ul>
    <li>Phục vụ net</li>
    <li>Phục vụ bida</li>
    <li>Thu ngân net bida</li>
    <li>Giữ xe</li>
    <li>Phục vụ gym</li>
    <li>Thu ngân gym</li>
  </ul>
</section>

<section>
  <h2>Form Ứng Tuyển</h2>
  <form id="applyForm">
    <input type="text" name="name" placeholder="Họ và tên" required />
    <input type="tel" name="phone" placeholder="Số điện thoại" required />
    <select name="position" required>
      <option value="">-- Chọn vị trí ứng tuyển --</option>
      <option>Phục vụ net</option>
      <option>Phục vụ bida</option>
      <option>Thu ngân net bida</option>
      <option>Giữ xe</option>
      <option>Phục vụ gym</option>
      <option>Thu ngân gym</option>
    </select>
    <textarea name="message" rows="4" placeholder="Ghi chú thêm (không bắt buộc)"></textarea>
    <button type="submit">Gửi Đơn Ứng Tuyển</button>
  </form>

  <div id="successMsg" class="success-message" style="display: none;">
    ✅ Ứng tuyển thành công! Cảm ơn bạn đã quan tâm đến Ways Station.
  </div>
</section>

<footer>
  <p>Liên hệ trực tiếp: 📞 <strong>0399013426</strong></p>
</footer>

<script>
  document.getElementById('applyForm').addEventListener('submit', function(e) {
    e.preventDefault(); // Ngăn không gửi form đi thật
    document.getElementById('successMsg').style.display = 'block';
    this.reset(); // Xóa nội dung form
  });
</script>

</body>
</html>
