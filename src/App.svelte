<script>
  // @ts-nocheck
  import { fade, fly, scale } from "svelte/transition";
  import { tweened } from "svelte/motion";
  import { cubicOut } from "svelte/easing";
  import { onMount } from "svelte";
  import Chart from "chart.js/auto";

 onMount(() => {
    // التحقق من وجود الجسر (Bridge) وتعيينه للمتغير
    if (window.my) {
      myApi = window.my;
    } else if (window.HylidBridge) {
      myApi = window.HylidBridge;
    }
    
    // تحميل البيانات من الذاكرة المحلية
    const saved = localStorage.getItem("my_expenses");
    if (saved) expenses = JSON.parse(saved);
  });


  // --- 1. الحالة (State) ---
  let page = "login"; // نبدأ بشاشة الدخول
  let isDarkMode = true;
  let budget = 2000;
  let searchTerm = "";
  let expenses = [
    { id: 1, amount: 850, category: "Shopping", date: "01 Jan" },
    { id: 2, amount: 120, category: "Food", date: "31 Dec" },
  ];
  let amount = "";
  let category = "Shopping";
  let chart;
  let chartCanvas;
  let myApi; // Declare myApi variable



  // --- 2. المنطق التفاعلي ---
  const displayTotal = tweened(0, { duration: 1000, easing: cubicOut });
  $: totalAmount = expenses.reduce((s, e) => s + Number(e.amount), 0);
  $: displayTotal.set(totalAmount);
  $: spentPercentage = Math.min((totalAmount / budget) * 100, 100);
  $: accentColor = spentPercentage >= 80 ? "#f97316" : "#6366f1";

  // حفظ واسترجاع البيانات
  onMount(() => {
    const saved = localStorage.getItem("my_expenses");
    if (saved) expenses = JSON.parse(saved);
  });

  $: if (typeof window !== "undefined") {
    localStorage.setItem("my_expenses", JSON.stringify(expenses));
  }

  // تحديث الرسم البياني
  $: if (chart && page === "home") {
    chart.data.datasets[0].backgroundColor = [
      accentColor,
      isDarkMode ? "#1e1e22" : "#e2e8f0",
    ];
    chart.data.datasets[0].data = [spentPercentage, 100 - spentPercentage];
    chart.update();
  }

  function initChart(node) {
    chart = new Chart(node, {
      type: "doughnut",
      data: {
        datasets: [
          {
            data: [spentPercentage, 100 - spentPercentage],
            backgroundColor: [accentColor, isDarkMode ? "#1e1e22" : "#e2e8f0"],
            borderWidth: 0,
            borderRadius: 10,
          },
        ],
      },
      options: {
        cutout: "80%",
        plugins: { legend: { display: false } },
        maintainAspectRatio: false,
      },
    });

    return {
      destroy() {
        if (chart) chart.destroy();
        chart = null;
      },
    };
  }

  function handleLogin() {
    page = "home";
  }
 function addExpense() {
    // تحويل القيمة لرقم والتأكد أنها ليست فارغة وليست صفراً
    const numericAmount = Number(amount);
    
    if (!numericAmount || numericAmount <= 0) {
      alert("Please enter a valid amount");
      return;
    }

    expenses = [
      { id: Date.now(), amount: numericAmount, category, date: "Today" },
      ...expenses,
    ];
    amount = "";
    page = "home";
  }
  // تعريف المتغيرات لتكون تفاعلية في Svelte
  let authCode = "";
  let token = "";
  let authCodeSpan; // مرجع لعنصر الـ span إذا كنت تحتاجه

  // دالة تسجيل الدخول (Authentication)
  async function authenticate() {
    if (typeof myApi === "undefined") {
      alert(
        "Hylid Bridge not detected. This function only works in the mini-app environment.",
      );
      return;
    }

    myApi.getAuthCode({
      scopes: ["auth_base", "USER_ID"],
      success: async (res) => {
        authCode = res.authCode;

        try {
          const response = await fetch(
            "https://its.mouamle.space/api/auth-with-superQi",
            {
              method: "POST",
              headers: { "Content-Type": "application/json" },
              body: JSON.stringify({ token: authCode }),
            },
          );

          const data = await response.json();
          token = data.token;
          myApi.alert({ content: "Login successful ✅" });
        } catch (err) {
          myApi.alert({ content: "Auth error: " + err.message });
        }
      },
      fail: (res) => {
        console.error("Auth Fail:", res);
        myApi.alert({ content: "Login failed" });
      },
    });
  }

  // دالة الدفع (Payment)
  async function pay() {
    if (!token) {
      if (typeof myApi !== "undefined") {
        myApi.alert({ content: "Please login first" });
      } else {
        alert("Please login first");
      }
      return;
    }

    try {
      const response = await fetch("https://its.mouamle.space/api/payment", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
          Authorization: token,
        },
      });

      const data = await response.json();

      myApi.tradePay({
        paymentUrl: data.url,
        success: () => {
          myApi.alert({ content: "Payment successful" });
        },
      });
    } catch (err) {
      myApi.alert({ content: "Payment failed" });
    }
  }

  // دالة نسخ الكود
  function copyAuthCode() {
    if (authCode) {
      navigator.clipboard.writeText(authCode).then(() => {
        alert("Auth Code copied!");
      });
    } else {
      alert("No code to copy. Please login first.");
    }
  }

  // دالة المسح (Scan)
  function Scan() {
    if (typeof myApi !== "undefined") {
      myApi.scan({
        type: "qr",
        success: (res) => {
          processScanResult(res.code);
        },
        fail: (res) => {
          console.error("Scan Error:", res);
        },
      });
    } else {
      alert("Simulating QR scan in browser.");
      processScanResult("MOCK_QR_CODE");
    }
  }

  // دالة معالجة نتيجة المسح
  function processScanResult(code) {
    console.log("Scan Result:", code);
    // أضف منطقك هنا
  }
</script>

```
<div class="phone-frame">
  <div class="phone-notch"></div>

  <main class="app" class:light={!isDarkMode}>
    {#if page === "login"}
      <section class="login-view" in:fade>
        <div class="logo">S</div>
        <h2>Welcome Back</h2>
        <p>Login to manage your expenses</p>
        <div class="input-box">
          <input type="email" placeholder="Email" />
          <input type="password" placeholder="Password" />
          <button class="primary-btn" on:click={handleLogin}>Sign In</button>
        </div>
      </section>
    {:else if page === "home"}
      <header class="header" in:fade>
        <div class="user-tag">Hi, User</div>
        <div class="nav-right">
          <button
            class="mode-toggle"
            on:click={() => (isDarkMode = !isDarkMode)}
          >
            {isDarkMode ? "☀️" : "🌙"}
          </button>
          <button class="exit-btn" on:click={() => (page = "login")}
            >Logout</button
          >
        </div>
      </header>

      <div class="fixed-section" in:fly={{ y: 20 }}>
        <div class="balance-card">
          <small>TOTAL SPENT</small>
          <h2 style="color: {accentColor}">${$displayTotal.toFixed(0)}</h2>
        </div>

        <div class="bento-grid">
          <div class="card chart-container">
            <div class="canvas-wrapper">
              <canvas bind:this={chartCanvas} use:initChart></canvas>
            </div>
            <span class="pct" style="color: {accentColor}"
              >{spentPercentage.toFixed(0)}%</span
            >
          </div>
          <div class="action-btns">
            <button class="add-btn" on:click={() => (page = "add")}
              >+ Add</button
            >
<button class="scan-btn" on:click={Scan}>Scan</button>          </div>
        </div>
      </div>

      <div class="scroll-section">
        <div class="actions">
          <button on:click={authenticate} class="btn auth">Login (Auth)</button>
          <button on:click={copyAuthCode} class="btn copy" disabled={!authCode}
            >Copy Auth Code</button
          >
          <button on:click={pay} class="btn pay" disabled={!token}
            >Pay Now</button
          >
        </div>
      </div>
      <p class="auth-text">Auth Code: <span id="authCode">---</span></p>
      <div class="history-title">History</div>
      <div class="list">
        {#each expenses as ex (ex.id)}
          <div class="item" in:fly={{ y: 10 }}>
            <div class="item-info">
              <div class="avatar">{ex.category[0]}</div>
              <div>
                <strong>{ex.category}</strong>
                <small>{ex.date}</small>
              </div>
            </div>
            <div class="item-amount">
              <span class="val">-${ex.amount}</span>
              <button
                on:click={() =>
                  (expenses = expenses.filter((e) => e.id !== ex.id))}>✕</button
              >
            </div>
          </div>
        {/each}
        <div class="bottom-gap"></div>
      </div>
    {:else if page === "add"}
      <section class="add-view" in:fly={{ y: 50 }}>
        <div class="modal">
          <h3>Log Expense</h3>
          <input type="number" bind:value={amount} placeholder="Amount" />
          <select bind:value={category}>
            <option>Shopping</option>
            <option>Food</option>
            <option>Bills</option>
          </select>
          <button class="primary-btn" on:click={addExpense}>Save</button>
          <button class="text-btn" on:click={() => (page = "home")}
            >Cancel</button
          >
        </div>
      </section>
    {/if}
  </main>
</div>

<style>
  /* Phone Frame */
  .phone-frame {
    width: 300px;
    height: 600px;
    margin: 10px auto;
    border: 8px solid #1a1a1a;
    border-radius: 40px;
    background: #000;
    position: relative;
    overflow: hidden;
    box-shadow: 0 20px 50px rgba(0, 0, 0, 0.5);
    font-family: sans-serif;
  }
  .phone-notch {
    position: absolute;
    top: 0;
    left: 50%;
    transform: translateX(-50%);
    width: 100px;
    height: 16px;
    background: #1a1a1a;
    border-bottom-left-radius: 10px;
    border-bottom-right-radius: 10px;
    z-index: 10;
  }

  /* App General */
  .app {
    --bg: #050505;
    --card: #111;
    --text: #fff;
    --border: #222;
    background: var(--bg);
    color: var(--text);
    height: 100%;
    display: flex;
    flex-direction: column;
    padding: 30px 15px 0 15px;
    transition: 0.3s;
  }
  .light {
    --bg: #f8fafc;
    --card: #fff;
    --text: #000;
    --border: #e2e8f0;
  }

  /* Login View */
  .login-view {
    height: 60%;
    display: flex;
    flex-direction: column;
    justify-content: center;
    text-align: center;
  }
  .logo {
    width: 80px;
    height: 80px;
    background: #161617;
    border-radius: 20px;
    margin: 0 auto 15px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: bold;
    font-size: 1.5rem;
    color: #fff;
  }
  .login-view h2 {
    font-size: 1.2rem;
    margin-bottom: 5px;
  }
  .login-view p {
    font-size: 0.7rem;
    opacity: 0.5;
    margin-bottom: 20px;
  }
  img {
    width: 70%;
    height: 70%;
  }
  /* Header */
  .header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 15px;
  }
  .nav-right {
    display: flex;
    align-items: center;
    gap: 10px;
  }
  .user-tag {
    font-size: 0.7rem;
    background: var(--card);
    padding: 4px 8px;
    border-radius: 10px;
    border: 1px solid var(--border);
  }
  .exit-btn {
    font-size: 1rem;
    opacity: 0.5;
    background: none;
    border: 1px solid var(--border);
    color: var(--text);
    cursor: pointer;
  }
  .mode-toggle {
    background: none;
    border: none;
    cursor: pointer;
    color: var(--text);
    font-size: 0.9rem;
  }

  /* Fixed Hero Section */
  .balance-card {
    text-align: center;
    margin-bottom: 10px;
  }
  .balance-card h2 {
    font-size: 2.2rem;
    margin: 0;
    font-weight: 200;
  }
  .balance-card small {
    font-size: 0.55rem;
    opacity: 0.4;
    letter-spacing: 1px;
  }

  .bento-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
    margin-bottom: 15px;
  }
  .card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 18px;
    position: relative;
  }
  .chart-container {
    height: 90px;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .canvas-wrapper {
    width: 65px;
    height: 65px;
  }
  .pct {
    position: absolute;
    font-size: 0.75rem;
    font-weight: bold;
  }

  .action-btns {
    display: flex;
    flex-direction: column;
    gap: 6px;
  }
  .add-btn {
    flex: 0.45;
    background: #6366f1;
    color: #fff;
    border: none;
    border-radius: 14px;
    font-weight: bold;
    font-size: 0.96rem;
    cursor: pointer;
  }
  .scan-btn {
    flex: 0.45;
    background: var(--card);
    border: 1px solid var(--border);
    color: var(--text);
    border-radius: 14px;
    font-size: 0.96rem;
    cursor: pointer;
  }

  /* Scroll List */
  .scroll-section {
    flex: 1;
    display: flex;
    flex-direction: column;
    overflow: hidden;
  }
  .history-title {
    font-size: 0.75rem;
    font-weight: bold;
    margin-bottom: 8px;
  }
  .list {
    flex: 1;
    overflow-y: auto;
    scrollbar-width: none;
  }
  .list::-webkit-scrollbar {
    display: none;
  }
  .item {
    background: var(--card);
    border: 1px solid var(--border);
    padding: 8px 10px;
    border-radius: 14px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 6px;
  }
  .item-info {
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .avatar {
    width: 26px;
    height: 26px;
    background: var(--bg);
    border-radius: 8px;
    font-size: 0.7rem;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: bold;
  }
  .item-info strong {
    font-size: 0.75rem;
    display: block;
  }
  .item-info small {
    font-size: 0.6rem;
    opacity: 0.4;
  }
  .item-amount {
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .val {
    font-size: 0.75rem;
    font-weight: bold;
    color: #ef4444;
  }
  .item-amount button {
    background: none;
    border: none;
    color: var(--text);
    opacity: 0.2;
    cursor: pointer;
  }

  /* Utility Classes */
  .primary-btn {
    width: 80%;
    padding: 12px;
    background: #6366f1;
    color: #fff;
    border: none;
    border-radius: 12px;
    font-weight: bold;
    cursor: pointer;
    margin-top: 10px;
  }
  .text-btn {
    width: 80%;
    background: none;
    border: none;
    color: var(--sub);
    font-size: 0.7rem;
    margin-top: 10px;
    cursor: pointer;
  }
  input,
  select {
    width: 80%;
    padding: 10px;
    margin-bottom: 10px;
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 10px;
    color: var(--text);
    font-size: 0.8rem;
  }
  .bottom-gap {
    height: 30px;
  }
  .add-view {
    height: 100%;
    display: flex;
    align-items: center;
  }
  .modal {
    background: var(--card);
    border: 1px solid var(--border);
    padding: 20px;
    border-radius: 20px;
    width: 100%;
  }

  .actions {
    display: flex;
    flex-direction: row;
    gap: 5px;
    justify-content: center;
    margin-bottom: 10px;
  }

  .auth {
    background-color: #4a90e2;
    color: white;
    width: 100px;
    height: 80px;
  }
  .pay {
    background-color: #48bb78;
    color: white;
    width: 100px;
    height: 80px;
  }
  .copy {
    background-color: #a0aec0;
    color: white;
    width: 100px;
    height: 80px;
  }
  .scan {
    background-color: #ed8936;
    color: white;
    width: 100px;
    height: 80px;
  }
</style>
