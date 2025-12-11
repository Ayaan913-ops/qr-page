<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>NAS Revolution Centre – Payment QR</title>

<style>
  @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap');

  body {
    margin: 0;
    font-family: "Poppins", sans-serif;
    background: linear-gradient(135deg, #0a0e1a, #0f1423, #1a1f3a);
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
    color: white;
  }

  .container {
    text-align: center;
    max-width: 420px;
    width: 100%;
    background: rgba(255, 255, 255, 0.05);
    padding: 30px;
    border-radius: 20px;
    backdrop-filter: blur(12px);
    border: 1px solid rgba(255, 255, 255, 0.1);
    box-shadow: 0 0 25px rgba(168, 85, 247, 0.3);
    animation: fadeIn 0.8s ease;
  }

  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
  }

  h1 {
    font-size: 1.9rem;
    font-weight: 700;
    margin-bottom: 10px;
    color: #c084fc;
    text-shadow: 0 0 8px rgba(168, 85, 247, 0.7);
  }

  p {
    color: #cbd5e1;
    font-size: 0.95rem;
    margin-bottom: 16px;
  }

  .qr-box {
    background: rgba(255, 255, 255, 0.07);
    padding: 18px;
    border-radius: 16px;
    border: 1px solid rgba(168, 85, 247, 0.4);
    box-shadow: 0 0 15px rgba(168, 85, 247, 0.4);
  }

  img {
    width: 100%;
    border-radius: 10px;
  }

  .name {
    margin-top: 12px;
    font-size: 1.1rem;
    font-weight: 600;
    color: #a855f7;
    text-shadow: 0 0 8px rgba(168, 85, 247, 0.6);
  }

  footer {
    margin-top: 22px;
    font-size: 0.8rem;
    color: #94a3b8;
  }
</style>
</head>

<body>

<div class="container">
  <h1>NAS Revolution Centre</h1>
  <p>Scan the QR below to make a secure payment</p>

  <div class="qr-box">
    <img src="payment-qr.png" alt="Payment QR Code" />
  </div>

  <div class="name">MD SHADAAN</div>

  <footer>Powered by PhonePe • NAS Revolution Centre</footer>
</div>

</body>
</html>