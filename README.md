<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GRAT on Sui - Whitepaper</title>
<style>
  *{margin:0;padding:0;box-sizing:border-box}
  body{font-family:'Segoe UI',Arial,sans-serif;background:#0b0b0f;color:#fff;line-height:1.7}
  /* STICKY TOP - LOGO ALWAYS VISIBLE */
  .topbar{position:sticky;top:0;z-index:999;background:rgba(5,10,8,0.95);backdrop-filter:blur(10px);border-bottom:3px solid #ffd700;padding:8px 16px;display:flex;align-items:center;justify-content:center;gap:10px}
  .topbar img{width:42px;height:42px;object-fit:cover;border-radius:10px;border:2px solid #ffd700}
  .topbar b{font-size:20px;letter-spacing:2px}
  .topbar b span{color:#ffd700}
  .topbar a{background:#ffd700;color:#000;padding:6px 16px;border-radius:20px;font-weight:800;font-size:13px;text-decoration:none;margin-left:8px}
  .hero{background:linear-gradient(135deg,#0a1f14,#111827,#3b2a00);text-align:center;padding:50px 20px 45px;border-bottom:5px solid #ffd700;position:relative;overflow:hidden}
  .hero::before{content:"";position:absolute;inset:0;background:url('https://files.catbox.moe/kjpxot.jpg') center/320px no-repeat;opacity:0.08;pointer-events:none}
  .hero h1{font-size:56px;letter-spacing:4px;position:relative}
  .hero h1 span{color:#ffd700}
  .hero p{font-size:18px;color:#e5e5e5;max-width:720px;margin:14px auto;position:relative}
  .badge{display:inline-block;background:#ffd700;color:#000;padding:8px 22px;border-radius:30px;font-weight:800;font-size:14px;position:relative}
  .logo{width:230px;max-width:80%;height:auto;border-radius:18px;border:3px solid #ffd700;box-shadow:0 0 30px rgba(255,215,0,0.5);margin:18px 0;position:relative}
  .container{max-width:880px;margin:0 auto;padding:30px 20px 60px}
  .card{border-radius:18px;padding:30px;margin-bottom:24px;border:1px solid rgba(255,255,255,0.15)}
  .card h2{font-size:28px;margin-bottom:14px}
  .card p{font-size:16px}
  .box{background:rgba(0,0,0,0.45);border:1px dashed #fff;border-radius:12px;padding:16px;word-break:break-all;font-size:13px;margin:14px 0}
  .grid{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-top:14px}
  .mini{background:rgba(0,0,0,0.35);border-radius:12px;padding:18px;text-align:center}
  .mini b{font-size:24px;display:block}
  .mini span{font-size:13px;opacity:0.85}
  .btn{display:inline-block;padding:14px 28px;border-radius:30px;font-weight:800;text-decoration:none;margin:8px 5px}
  .center{text-align:center}
  .footer{text-align:center;padding:30px;color:#999;font-size:13px}
  @media(max-width:600px){.hero h1{font-size:36px}.grid{grid-template-columns:1fr}.logo{width:200px}.topbar b{font-size:16px}.topbar a{display:none}}
  .s1{background:linear-gradient(135deg,#2b1d00,#4a3300);border-color:#ffd700}
  .s1 h2{color:#ffd700;border-left:6px solid #ffd700;padding-left:12px}
  .s1 b{color:#ffe27a}
  .s2{background:linear-gradient(135deg,#052e16,#0a5c2e);border-color:#22c55e}
  .s2 h2{color:#86efac;border-left:6px solid #22c55e;padding-left:12px}
  .s2 b{color:#bbf7d0}
  .s3{background:linear-gradient(135deg,#0a1a3d,#1e3a8a);border-color:#60a5fa}
  .s3 h2{color:#93c5fd;border-left:6px solid #60a5fa;padding-left:12px}
  .s3 .mini b{color:#dbeafe}
  .s3 .btn{background:#60a5fa;color:#000}
  .s4{background:linear-gradient(135deg,#2e1065,#6d28d9);border-color:#c084fc}
  .s4 h2{color:#e9d5ff;border-left:6px solid #c084fc;padding-left:12px}
  .s4 b{color:#f5d0fe}
  .s5{background:linear-gradient(135deg,#450a0a,#991b1b);border-color:#f87171}
  .s5 h2{color:#fecaca;border-left:6px solid #f87171;padding-left:12px}
  .s5 b{color:#fff}
  .s6{background:linear-gradient(135deg,#042f2e,#0f766e);border-color:#2dd4bf}
  .s6 h2{color:#99f6e4;border-left:6px solid #2dd4bf;padding-left:12px}
  .s6 li{list-style:none;background:rgba(0,0,0,0.3);padding:12px 16px;border-radius:10px;margin:10px 0;border-left:4px solid #2dd4bf}
  .s7{background:linear-gradient(135deg,#431407,#ea580c);border-color:#fb923c}
  .s7 h2{color:#fed7aa;border-left:6px solid #fb923c;padding-left:12px}
  .s8{background:linear-gradient(135deg,#4a044e,#a21caf);border-color:#f0abfc}
  .s8 h2{color:#f5d0fe;border-left:6px solid #f0abfc;padding-left:12px}
  .s8 .btn{background:#ffd700;color:#000}
  .s8 .btn-outline{background:transparent;color:#fff;border:2px solid #fff}
  .s9{background:#1f2937;border-color:#6b7280}
  .s9 h2{color:#d1d5db}
  .s9 p{color:#9ca3af;font-size:14px}
</style>
</head>
<body>

<!-- LOGO DA RUBUTU SUNA BINE KA A SAMA KO DA YAUSHE -->
<div class="topbar">
  <img src="https://files.catbox.moe/kjpxot.jpg" alt="GRAT">
  <b>GRAT <span>ON SUI</span></b>
  <a href="https://app.cetus.zone" target="_blank">Buy 🚀</a>
</div>

<div class="hero">
  <div class="badge">COMMUNITY TOKEN ON SUI</div><br>
  <img src="https://files.catbox.moe/kjpxot.jpg" alt="GRAT Logo" class="logo">
  <h1>GRAT <span>ON SUI</span></h1>
  <p><b>GRAT = Growth, Reward And Trust</b><br>Built by the community, for the community.</p>
  <p>200K Fixed Supply | No Mint | Smart Contract Verified on SuiVision</p>
  <a class="btn" style="background:#ffd700;color:#000" href="https://app.cetus.zone" target="_blank">Buy on Cetus 🚀</a>
  <a class="btn" style="background:transparent;color:#fff;border:2px solid #fff" href="https://gratonsui.com" target="_blank">gratonsui.com</a>
</div>

<div class="container">
  <div class="card s1">
    <h2>1. What Is GRAT?</h2>
    <p><b>G - Growth:</b> GRAT grows together with the Community. We are not here to disappear, we are here to grow.</p>
    <p><b>R - Reward:</b> Everyone who holds, supports and shares GRAT will be rewarded. Community first.</p>
    <p><b>T - Trust:</b> Truth and trust are our foundation. Smart Contract Verified, Liquidity Locked, Supply Fixed.</p>
    <p style="margin-top:12px"><b>GRAT is not just a memecoin. GRAT is a promise.</b></p>
  </div>
  <div class="card s2">
    <h2>2. Letter From The Team</h2>
    <p>Many people see GRAT and hesitate because they see "Proceed with caution" in wallet. We understand that fear. It is normal.</p>
    <p style="margin-top:10px">But here is the truth: GRAT is not here for a quick pump and dump. We are not here to run away. We are here for the Community.</p>
    <p style="margin-top:10px"><b>Our Smart Contract is VERIFIED on SuiVision.</b> Our source code is public for everyone to see. No hidden mint, no hidden functions.</p>
    <p style="margin-top:10px">Wallet display verification is still in progress. That is why your wallet may still show "Proceed with caution" - this is normal for new tokens on Sui, it does not mean GRAT is a scam.</p>
    <p style="margin-top:10px"><i>Verified is not our dream. Verified is our starting point.</i></p>
  </div>
  <div class="card s3">
    <h2>3. Token Information</h2>
    <div class="grid">
      <div class="mini"><b>$GRT</b><span>Ticker</span></div>
      <div class="mini"><b>200,000</b><span>Total Supply</span></div>
      <div class="mini"><b>Sui Network</b><span>Network</span></div>
      <div class="mini"><b>9 Decimals</b><span>Decimals</span></div>
    </div>
    <h3 style="margin-top:16px;color:#dbeafe">Contract Address</h3>
    <div class="box">0x1eb5e3aba930dde9489929b045a9d4f3d63334246e6e6bcdfdf9fc6cc34b6e21::grt::GRT</div>
    <a class="btn" href="https://suivision.xyz/package/0x1eb5e3aba930dde9489929b045a9d4f3d63334246e6e6bcdfdf9fc6cc34b6e21?tab=Code" target="_blank">View Verified Contract ✅</a>
  </div>
  <div class="card s4">
    <h2>4. Tokenomics & Distribution</h2>
    <p>Community - <b>75,000 $GRT (37.5%)</b> - Airdrops, rewards and growth.</p>
    <p>Liquidity Pool - <b>67,000 $GRT (33.5%)</b> - For trading on Cetus. LOCKED 🔒</p>
    <p>Marketers - <b>50,000 $GRT (25%)</b> - Marketing, partnerships and awareness.</p>
    <p>Investors - <b>7,000 $GRT (3.5%)</b> - 1,750 x 4 Investors.</p>
    <p>Funder - <b>1,000 $GRT (0.5%)</b> - For initial funding.</p>
    <p style="margin-top:10px">✅ 75,000 + 67,000 + 50,000 + 7,000 + 1,000 = 200,000 $GRT (100%)</p>
  </div>
  <div class="card s5">
    <h2>5. Liquidity Lock & Supply Security</h2>
    <p>🔒 <b>Liquidity Pool of 67,000 $GRT is LOCKED.</b> No one can remove the Liquidity, not even the Team. Community funds are safe. Status: LOCKED ✅</p>
    <p style="margin-top:10px">Total Supply is fixed at 200,000 $GRT. No further minting will occur. No mint authority. Proven in Verified Source Code on SuiVision.</p>
  </div>
  <div class="card s6">
    <h2>6. Roadmap</h2>
    <ul>
      <li><b>Phase 1 - Launch:</b> Token Creation, Website, Telegram & X Community</li>
      <li><b>Phase 2 - Community:</b> Distribution of 75,000 $GRT</li>
      <li><b>Phase 3 - Trading:</b> Liquidity Pool 67,000 $GRT on Cetus - LOCKED 🔒</li>
      <li><b>Phase 4 - Growth:</b> More holders, partnerships, Verification ✅</li>
      <li><b>Phase 5 - Launched:</b> Official Market Launch - 30 November 2026 ✅</li>
      <li><b>Phase 6 - Exchange:</b> CEX Listing - From DEX to Centralized Exchange 🚀</li>
    </ul>
  </div>
  <div class="card s7">
    <h2>7. How To Buy</h2>
    <p>1. Download Sui Wallet<br>2. Buy SUI<br>3. Go to Cetus - app.cetus.zone<br>4. Paste Contract Address<br>5. Swap SUI for $GRT</p>
    <p style="margin-top:10px">⚠️ Always verify you are using the official Contract Address. Beware of fake tokens.</p>
  </div>
  <div class="card s8 center">
    <h2>8. Listing Information</h2>
    <p><b style="font-size:24px;color:#fff">Launched - 30 November 2026 ✅</b></p>
    <p>6:00 PM WAT (Nigeria) / 12:00 PM EST (New York) / 9:00 AM PST (California)</p>
    <p>Platform: Cetus - Live Trading Now</p>
    <br>
    <a class="btn" href="https://t.me/GRATonSui_Official" target="_blank">Join Telegram</a>
    <a class="btn btn-outline" href="https://x.com/GRATonSui" target="_blank">Follow on X</a>
  </div>
  <div class="card s9">
    <h2>9. Disclaimer</h2>
    <p>Crypto is volatile. $GRT is a meme token for community and fun. Not financial advice. Do your own research. Only invest what you can afford to lose.</p>
  </div>
</div>

<div class="footer">
  <img src="https://files.catbox.moe/kjpxot.jpg" alt="GRAT Logo" style="width:100px;height:auto;border-radius:12px;border:2px solid #ffd700;margin-bottom:10px"><br>
  GRAT = Growth, Reward And Trust | https://gratonsui.com<br>
  © 2026 GRAT on Sui. All rights reserved.
</div>

</body>
</html>
