import { useState, useRef, useEffect } from "react";

// ── TRANSLATIONS ──────────────────────────────────────────────
const T = {
  ru: {
    title: "Kaspi Эксперт",
    subtitle: "Ассистент продавца",
    online: "онлайн",
    placeholder: "Задайте вопрос о Kaspi Магазине...",
    hint: "Enter — отправить · Shift+Enter — новая строка",
    welcome: "👋 Привет! Я знаю всё о Kaspi Магазине — задай любой вопрос о регистрации, товарах, заказах, рекламе и финансах.",
    frequent: "Частые вопросы",
    newChat: "Новый чат",
    history: "История",
    favorites: "Избранное",
    tools: "Инструменты",
    emptyHistory: "История пуста",
    emptyFav: "Нет сохранённых ответов",
    copied: "Скопировано!",
    saved: "Сохранено!",
    calc: "Калькулятор комиссии",
    checklist: "Чеклист продавца",
    templates: "Шаблоны описаний",
    price: "Цена товара (₸)",
    category: "Категория",
    calculate: "Рассчитать",
    commission: "Комиссия Kaspi",
    youGet: "Вы получите",
    checklistTitle: "Старт на Kaspi — пошаговый чеклист",
    templatesTitle: "Готовые шаблоны описаний",
    copy: "Копировать",
    quick: [
      { icon: "💰", text: "Какие комиссии берёт Kaspi?" },
      { icon: "📦", text: "Как добавить товар в магазин?" },
      { icon: "📢", text: "Как настроить Kaspi Ads?" },
      { icon: "🔄", text: "Как обработать возврат?" },
      { icon: "💳", text: "Когда приходят выплаты?" },
      { icon: "🏪", text: "Как зарегистрировать магазин?" },
    ],
    sections: [
      { icon: "🏪", label: "Регистрация" },
      { icon: "📦", label: "Товары" },
      { icon: "🚚", label: "Заказы" },
      { icon: "📢", label: "Реклама" },
      { icon: "💰", label: "Финансы" },
    ],
    sectionQuestions: [
      "Как зарегистрировать магазин на Kaspi?",
      "Как добавить товар в Kaspi Магазин?",
      "Как обрабатывать заказы на Kaspi?",
      "Как настроить Kaspi Ads?",
      "Какие комиссии берёт Kaspi и когда выплаты?",
    ],
  },
  kz: {
    title: "Kaspi Сарапшы",
    subtitle: "Сатушы көмекшісі",
    online: "онлайн",
    placeholder: "Kaspi Дүкен туралы сұрақ қойыңыз...",
    hint: "Enter — жіберу · Shift+Enter — жаңа жол",
    welcome: "👋 Сәлем! Мен Kaspi Дүкен туралы бәрін білемін — тіркелу, тауарлар, тапсырыстар, жарнама және қаржы туралы сұрақ қойыңыз.",
    frequent: "Жиі сұрақтар",
    newChat: "Жаңа чат",
    history: "Тарих",
    favorites: "Таңдаулы",
    tools: "Құралдар",
    emptyHistory: "Тарих бос",
    emptyFav: "Сақталған жауаптар жоқ",
    copied: "Көшірілді!",
    saved: "Сақталды!",
    calc: "Комиссия калькуляторы",
    checklist: "Сатушы чек-листі",
    templates: "Сипаттама үлгілері",
    price: "Тауар бағасы (₸)",
    category: "Санат",
    calculate: "Есептеу",
    commission: "Kaspi комиссиясы",
    youGet: "Сіз аласыз",
    checklistTitle: "Kaspi-де бастау — қадамдық чек-лист",
    templatesTitle: "Дайын сипаттама үлгілері",
    copy: "Көшіру",
    quick: [
      { icon: "💰", text: "Kaspi қандай комиссия алады?" },
      { icon: "📦", text: "Тауарды қалай қосуға болады?" },
      { icon: "📢", text: "Kaspi Ads қалай баптау керек?" },
      { icon: "🔄", text: "Қайтаруды қалай өңдеу керек?" },
      { icon: "💳", text: "Төлемдер қашан келеді?" },
      { icon: "🏪", text: "Дүкенді қалай тіркеуге болады?" },
    ],
    sections: [
      { icon: "🏪", label: "Тіркелу" },
      { icon: "📦", label: "Тауарлар" },
      { icon: "🚚", label: "Тапсырыстар" },
      { icon: "📢", label: "Жарнама" },
      { icon: "💰", label: "Қаржы" },
    ],
    sectionQuestions: [
      "Kaspi-де дүкенді қалай тіркеуге болады?",
      "Kaspi Дүкенге тауарды қалай қосуға болады?",
      "Kaspi-де тапсырыстарды қалай өңдеу керек?",
      "Kaspi Ads қалай баптау керек?",
      "Kaspi қандай комиссия алады және төлемдер қашан келеді?",
    ],
  },
};

// ── COMMISSION DATA ───────────────────────────────────────────
const CATEGORIES = {
  ru: [
    { label: "Электроника", rate: 0.05 },
    { label: "Одежда и обувь", rate: 0.12 },
    { label: "Красота и здоровье", rate: 0.10 },
    { label: "Дом и сад", rate: 0.10 },
    { label: "Спорт", rate: 0.10 },
    { label: "Детские товары", rate: 0.08 },
    { label: "Автотовары", rate: 0.08 },
    { label: "Продукты питания", rate: 0.06 },
  ],
  kz: [
    { label: "Электроника", rate: 0.05 },
    { label: "Киім және аяқ киім", rate: 0.12 },
    { label: "Сұлулық және денсаулық", rate: 0.10 },
    { label: "Үй және бақша", rate: 0.10 },
    { label: "Спорт", rate: 0.10 },
    { label: "Балалар тауарлары", rate: 0.08 },
    { label: "Автотауарлар", rate: 0.08 },
    { label: "Тамақ өнімдері", rate: 0.06 },
  ],
};

// ── CHECKLIST ─────────────────────────────────────────────────
const CHECKLIST = {
  ru: [
    { id: 1, text: "Зарегистрировать ИП или ТОО" },
    { id: 2, text: "Подать заявку на регистрацию магазина на kaspi.kz/business" },
    { id: 3, text: "Дождаться одобрения (1–3 рабочих дня)" },
    { id: 4, text: "Заполнить профиль магазина: название, логотип, описание" },
    { id: 5, text: "Настроить склад и адрес самовывоза" },
    { id: 6, text: "Добавить первые товары с фото и описанием" },
    { id: 7, text: "Настроить способы доставки" },
    { id: 8, text: "Пройти модерацию товаров" },
    { id: 9, text: "Настроить Kaspi Pay для приёма оплаты" },
    { id: 10, text: "Запустить первую рекламную кампанию в Kaspi Ads" },
  ],
  kz: [
    { id: 1, text: "ЖК немесе ЖШС тіркеу" },
    { id: 2, text: "kaspi.kz/business сайтында дүкен тіркеуге өтінім беру" },
    { id: 3, text: "Бекітуді күту (1–3 жұмыс күні)" },
    { id: 4, text: "Дүкен профилін толтыру: атауы, логотипі, сипаттамасы" },
    { id: 5, text: "Қойма мен өзіндік алу мекенжайын баптау" },
    { id: 6, text: "Фото мен сипаттамасы бар алғашқы тауарларды қосу" },
    { id: 7, text: "Жеткізу тәсілдерін баптау" },
    { id: 8, text: "Тауарларды модерациядан өткізу" },
    { id: 9, text: "Төлем қабылдау үшін Kaspi Pay баптау" },
    { id: 10, text: "Kaspi Ads-та алғашқы жарнама науқанын іске қосу" },
  ],
};

// ── TEMPLATES ─────────────────────────────────────────────────
const TEMPLATES = {
  ru: [
    {
      title: "Электроника",
      body: `✅ [Название товара] — [краткое УТП]

📌 Основные характеристики:
• [Характеристика 1]
• [Характеристика 2]
• [Характеристика 3]

🎯 Для кого подойдёт:
[Описание целевой аудитории]

📦 Комплектация:
• [Что входит в коробку]

⚡ Гарантия: [срок] | Доставка: [сроки]`,
    },
    {
      title: "Одежда",
      body: `👗 [Название товара]

🎨 Цвет: [цвет] | Материал: [состав]
📐 Размеры: [таблица размеров]

✨ Особенности:
• [Особенность 1]
• [Особенность 2]

🧺 Уход: [инструкция по стирке]

📦 В комплекте: [что входит]`,
    },
    {
      title: "Товары для дома",
      body: `🏠 [Название товара]

📏 Размеры: [Д × Ш × В] см
⚖️ Вес: [кг] | Материал: [материал]

🔧 Применение:
[Для чего используется]

✅ Преимущества:
• [Преимущество 1]
• [Преимущество 2]
• [Преимущество 3]

🚚 Доставка в течение [срок]`,
    },
  ],
  kz: [
    {
      title: "Электроника",
      body: `✅ [Тауар атауы] — [қысқаша артықшылық]

📌 Негізгі сипаттамалары:
• [Сипаттама 1]
• [Сипаттама 2]
• [Сипаттама 3]

🎯 Кімге сәйкес:
[Мақсатты аудиторияның сипаттамасы]

📦 Жиынтығы:
• [Қорапта не бар]

⚡ Кепілдік: [мерзім] | Жеткізу: [мерзімдер]`,
    },
    {
      title: "Киім",
      body: `👗 [Тауар атауы]

🎨 Түсі: [түс] | Материалы: [құрамы]
📐 Өлшемдері: [өлшем кестесі]

✨ Ерекшеліктері:
• [Ерекшелік 1]
• [Ерекшелік 2]

🧺 Күту: [жуу нұсқаулығы]

📦 Жиынтығы: [не кіреді]`,
    },
    {
      title: "Үй тауарлары",
      body: `🏠 [Тауар атауы]

📏 Өлшемдері: [Ұ × Е × Б] см
⚖️ Салмағы: [кг] | Материалы: [материал]

🔧 Қолдану:
[Не үшін қолданылады]

✅ Артықшылықтары:
• [Артықшылық 1]
• [Артықшылық 2]

🚚 [Мерзім] ішінде жеткізу`,
    },
  ],
};

// ── SYSTEM PROMPT ─────────────────────────────────────────────
const SYSTEM_PROMPT = `Ты — профессиональный эксперт и консультант по Kaspi Магазину (kaspi.kz). Ты знаешь абсолютно всё о работе продавца на платформе Kaspi.kz.

Твои знания охватывают регистрацию и настройку магазина, добавление товаров и карточек, заказы/доставку/возвраты, рекламу Kaspi Ads, комиссии и финансы.

Отвечай на том языке, на котором задан вопрос (русский или казахский). Давай конкретные, практические ответы с цифрами. Если информация могла измениться — предупреждай. Будь дружелюбным профессионалом.`;

// ── HELPERS ───────────────────────────────────────────────────
function fmt(n) { return n.toLocaleString("ru-RU"); }

// ── MAIN COMPONENT ────────────────────────────────────────────
export default function KaspiAssistant() {
  const [lang, setLang] = useState("ru");
  const t = T[lang];

  const [view, setView] = useState("chat"); // chat | history | favorites | tools
  const [tool, setTool] = useState("calc"); // calc | checklist | templates
  const [sideOpen, setSideOpen] = useState(false);

  const [messages, setMessages] = useState([]);
  const [input, setInput] = useState("");
  const [loading, setLoading] = useState(false);

  const [history, setHistory] = useState([]); // [{id, title, messages}]
  const [favorites, setFavorites] = useState([]); // [{id, text}]

  const [toast, setToast] = useState(null);

  // Calculator state
  const [price, setPrice] = useState("");
  const [catIdx, setCatIdx] = useState(0);
  const [calcResult, setCalcResult] = useState(null);

  // Checklist state
  const [checked, setChecked] = useState({});

  const bottomRef = useRef(null);
  const textareaRef = useRef(null);

  useEffect(() => { bottomRef.current?.scrollIntoView({ behavior: "smooth" }); }, [messages, loading]);

  function showToast(msg) {
    setToast(msg);
    setTimeout(() => setToast(null), 2000);
  }

  async function sendMessage(text) {
    const userText = text || input.trim();
    if (!userText || loading) return;
    setInput("");
    if (textareaRef.current) textareaRef.current.style.height = "auto";
    setView("chat");

    const newMessages = [...messages, { role: "user", content: userText }];
    setMessages(newMessages);
    setLoading(true);

    try {
      const res = await fetch("https://api.anthropic.com/v1/messages", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          model: "claude-sonnet-4-20250514",
          max_tokens: 1000,
          system: SYSTEM_PROMPT,
          messages: newMessages,
        }),
      });
      const data = await res.json();
      const reply = data.content?.find(b => b.type === "text")?.text || "Ошибка.";
      const final = [...newMessages, { role: "assistant", content: reply }];
      setMessages(final);
      // auto-save to history
      const title = userText.slice(0, 40) + (userText.length > 40 ? "…" : "");
      setHistory(h => {
        const existing = h.findIndex(x => x.id === "current");
        const entry = { id: Date.now(), title, messages: final };
        if (existing >= 0) { const n = [...h]; n[existing] = entry; return n; }
        return [entry, ...h].slice(0, 20);
      });
    } catch {
      setMessages([...newMessages, { role: "assistant", content: "Ошибка соединения." }]);
    }
    setLoading(false);
  }

  function handleKey(e) {
    if (e.key === "Enter" && !e.shiftKey) { e.preventDefault(); sendMessage(); }
  }

  function newChat() {
    if (messages.length > 0) {
      const title = messages[0]?.content?.slice(0, 40) + "…";
      setHistory(h => [{ id: Date.now(), title, messages }, ...h].slice(0, 20));
    }
    setMessages([]);
    setView("chat");
    setSideOpen(false);
  }

  function loadHistory(item) {
    setMessages(item.messages);
    setView("chat");
    setSideOpen(false);
  }

  function copyText(text) {
    navigator.clipboard.writeText(text).then(() => showToast(t.copied));
  }

  function saveFav(text) {
    setFavorites(f => [{ id: Date.now(), text }, ...f].slice(0, 50));
    showToast(t.saved);
  }

  function calcCommission() {
    const p = parseFloat(price.replace(/\s/g, ""));
    if (!p || p <= 0) return;
    const cats = CATEGORIES[lang];
    const rate = cats[catIdx].rate;
    const commission = p * rate;
    const net = p - commission;
    setCalcResult({ commission, net, rate });
  }

  // ── SIDEBAR ───────────────────────────────────────────────
  const Sidebar = () => (
    <div style={{
      position: "fixed", top: 0, left: 0, bottom: 0,
      width: sideOpen ? 260 : 0,
      background: "rgba(15,12,41,0.97)",
      backdropFilter: "blur(20px)",
      borderRight: "1px solid rgba(255,255,255,0.07)",
      zIndex: 100,
      overflow: "hidden",
      transition: "width 0.3s cubic-bezier(.4,0,.2,1)",
      display: "flex", flexDirection: "column",
    }}>
      <div style={{ padding: "20px 16px 12px", flexShrink: 0 }}>
        <div style={{ display: "flex", alignItems: "center", justifyContent: "space-between", marginBottom: 16 }}>
          <span style={{ color: "#fff", fontWeight: 700, fontSize: 15 }}>Kaspi Эксперт</span>
          <button onClick={() => setSideOpen(false)} style={iconBtn}>✕</button>
        </div>
        {/* Lang toggle */}
        <div style={{ display: "flex", background: "rgba(255,255,255,0.06)", borderRadius: 10, padding: 3, marginBottom: 14 }}>
          {["ru", "kz"].map(l => (
            <button key={l} onClick={() => setLang(l)} style={{
              flex: 1, padding: "6px 0", borderRadius: 8, border: "none",
              background: lang === l ? "linear-gradient(135deg,#7b3ff2,#4f8ef7)" : "transparent",
              color: lang === l ? "#fff" : "rgba(255,255,255,0.5)",
              fontSize: 13, fontWeight: 600, cursor: "pointer", transition: "all 0.2s",
              fontFamily: "inherit",
            }}>{l === "ru" ? "РУС" : "ҚАЗ"}</button>
          ))}
        </div>
        <button onClick={newChat} style={{
          width: "100%", padding: "10px 14px",
          background: "linear-gradient(135deg,#7b3ff2,#4f8ef7)",
          border: "none", borderRadius: 12, color: "#fff",
          fontSize: 13, fontWeight: 600, cursor: "pointer",
          display: "flex", alignItems: "center", gap: 8,
          fontFamily: "inherit", marginBottom: 8,
        }}>✏️ {t.newChat}</button>
      </div>

      {/* Sections */}
      <div style={{ padding: "0 16px 8px", flexShrink: 0 }}>
        <p style={sectionLabel}>Разделы</p>
        {t.sections.map((s, i) => (
          <button key={i} onClick={() => { sendMessage(t.sectionQuestions[i]); setSideOpen(false); }} style={sideBtn}>
            <span>{s.icon}</span><span>{s.label}</span>
          </button>
        ))}
      </div>

      {/* Nav */}
      <div style={{ padding: "0 16px 8px", flexShrink: 0 }}>
        <p style={sectionLabel}>Навигация</p>
        {[
          { id: "history", icon: "🕐", label: t.history },
          { id: "favorites", icon: "⭐", label: t.favorites },
          { id: "tools", icon: "🛠️", label: t.tools },
        ].map(n => (
          <button key={n.id} onClick={() => { setView(n.id); setSideOpen(false); }} style={{
            ...sideBtn,
            background: view === n.id ? "rgba(123,63,242,0.2)" : "transparent",
            borderColor: view === n.id ? "rgba(123,63,242,0.4)" : "transparent",
          }}>
            <span>{n.icon}</span><span>{n.label}</span>
          </button>
        ))}
      </div>
    </div>
  );

  // ── HISTORY VIEW ──────────────────────────────────────────
  const HistoryView = () => (
    <div style={contentArea}>
      <h2 style={viewTitle}>🕐 {t.history}</h2>
      {history.length === 0
        ? <p style={emptyText}>{t.emptyHistory}</p>
        : history.map(item => (
          <button key={item.id} onClick={() => loadHistory(item)} style={historyCard}>
            <span style={{ color: "#fff", fontSize: 13, textAlign: "left" }}>{item.title}</span>
            <span style={{ color: "rgba(255,255,255,0.3)", fontSize: 11 }}>💬 {item.messages.length}</span>
          </button>
        ))
      }
    </div>
  );

  // ── FAVORITES VIEW ────────────────────────────────────────
  const FavoritesView = () => (
    <div style={contentArea}>
      <h2 style={viewTitle}>⭐ {t.favorites}</h2>
      {favorites.length === 0
        ? <p style={emptyText}>{t.emptyFav}</p>
        : favorites.map(f => (
          <div key={f.id} style={favCard}>
            <p style={{ color: "rgba(255,255,255,0.8)", fontSize: 13, lineHeight: 1.6, whiteSpace: "pre-wrap", margin: 0 }}>{f.text}</p>
            <button onClick={() => copyText(f.text)} style={smallBtn}>{t.copy}</button>
          </div>
        ))
      }
    </div>
  );

  // ── TOOLS VIEW ────────────────────────────────────────────
  const ToolsView = () => (
    <div style={contentArea}>
      <h2 style={viewTitle}>🛠️ {t.tools}</h2>
      {/* Tool tabs */}
      <div style={{ display: "flex", gap: 8, marginBottom: 20, flexWrap: "wrap" }}>
        {[
          { id: "calc", label: "💰 " + t.calc },
          { id: "checklist", label: "✅ " + t.checklist },
          { id: "templates", label: "📝 " + t.templates },
        ].map(tb => (
          <button key={tb.id} onClick={() => setTool(tb.id)} style={{
            padding: "8px 14px", borderRadius: 10, border: "1px solid",
            borderColor: tool === tb.id ? "rgba(123,63,242,0.6)" : "rgba(255,255,255,0.1)",
            background: tool === tb.id ? "rgba(123,63,242,0.2)" : "rgba(255,255,255,0.04)",
            color: tool === tb.id ? "#c084fc" : "rgba(255,255,255,0.6)",
            fontSize: 12, fontWeight: 600, cursor: "pointer", fontFamily: "inherit",
            transition: "all 0.2s",
          }}>{tb.label}</button>
        ))}
      </div>

      {/* Calculator */}
      {tool === "calc" && (
        <div style={toolCard}>
          <h3 style={toolTitle}>💰 {t.calc}</h3>
          <label style={inputLabel}>{t.price}</label>
          <input
            type="number"
            value={price}
            onChange={e => setPrice(e.target.value)}
            placeholder="50000"
            style={toolInput}
          />
          <label style={inputLabel}>{t.category}</label>
          <select value={catIdx} onChange={e => setCatIdx(+e.target.value)} style={toolInput}>
            {CATEGORIES[lang].map((c, i) => (
              <option key={i} value={i}>{c.label} — {(c.rate * 100).toFixed(0)}%</option>
            ))}
          </select>
          <button onClick={calcCommission} style={primaryBtn}>{t.calculate}</button>
          {calcResult && (
            <div style={{ marginTop: 16, display: "flex", gap: 10 }}>
              <div style={resultBox}>
                <span style={resultLabel}>{t.commission}</span>
                <span style={resultValue}>−{fmt(Math.round(calcResult.commission))} ₸</span>
                <span style={{ color: "#f87171", fontSize: 11 }}>{(calcResult.rate * 100).toFixed(0)}%</span>
              </div>
              <div style={{ ...resultBox, borderColor: "rgba(74,222,128,0.3)" }}>
                <span style={resultLabel}>{t.youGet}</span>
                <span style={{ ...resultValue, color: "#4ade80" }}>{fmt(Math.round(calcResult.net))} ₸</span>
                <span style={{ color: "#4ade80", fontSize: 11 }}>{(100 - calcResult.rate * 100).toFixed(0)}%</span>
              </div>
            </div>
          )}
        </div>
      )}

      {/* Checklist */}
      {tool === "checklist" && (
        <div style={toolCard}>
          <h3 style={toolTitle}>✅ {t.checklistTitle}</h3>
          {CHECKLIST[lang].map(item => (
            <label key={item.id} style={{
              display: "flex", gap: 12, alignItems: "flex-start",
              padding: "10px 12px", borderRadius: 10, cursor: "pointer",
              background: checked[item.id] ? "rgba(74,222,128,0.07)" : "rgba(255,255,255,0.03)",
              border: "1px solid",
              borderColor: checked[item.id] ? "rgba(74,222,128,0.2)" : "rgba(255,255,255,0.06)",
              marginBottom: 6, transition: "all 0.2s",
            }}>
              <input
                type="checkbox"
                checked={!!checked[item.id]}
                onChange={() => setChecked(c => ({ ...c, [item.id]: !c[item.id] }))}
                style={{ marginTop: 2, accentColor: "#7b3ff2", width: 16, height: 16, flexShrink: 0 }}
              />
              <span style={{
                fontSize: 13, lineHeight: 1.5,
                color: checked[item.id] ? "rgba(255,255,255,0.35)" : "rgba(255,255,255,0.8)",
                textDecoration: checked[item.id] ? "line-through" : "none",
                transition: "all 0.2s",
              }}>
                <span style={{ color: "rgba(255,255,255,0.25)", marginRight: 6, fontSize: 11 }}>{item.id}.</span>
                {item.text}
              </span>
            </label>
          ))}
          <p style={{ fontSize: 12, color: "rgba(255,255,255,0.3)", marginTop: 10 }}>
            {Object.values(checked).filter(Boolean).length} / {CHECKLIST[lang].length} выполнено
          </p>
        </div>
      )}

      {/* Templates */}
      {tool === "templates" && (
        <div>
          <h3 style={{ ...toolTitle, marginBottom: 12 }}>📝 {t.templatesTitle}</h3>
          {TEMPLATES[lang].map((tmpl, i) => (
            <div key={i} style={{ ...toolCard, marginBottom: 12 }}>
              <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 10 }}>
                <span style={{ color: "#c084fc", fontWeight: 600, fontSize: 14 }}>{tmpl.title}</span>
                <button onClick={() => copyText(tmpl.body)} style={smallBtn}>{t.copy}</button>
              </div>
              <pre style={{
                color: "rgba(255,255,255,0.65)", fontSize: 12, lineHeight: 1.7,
                whiteSpace: "pre-wrap", margin: 0, fontFamily: "inherit",
              }}>{tmpl.body}</pre>
            </div>
          ))}
        </div>
      )}
    </div>
  );

  // ── CHAT VIEW ─────────────────────────────────────────────
  const ChatView = () => (
    <>
      <div style={{
        flex: 1, width: "100%", maxWidth: 740,
        padding: "8px 24px 16px",
        zIndex: 1,
        display: "flex", flexDirection: "column", gap: 14,
        minHeight: "calc(100vh - 200px)",
      }}>
        {messages.length === 0 && (
          <div style={{ paddingTop: 8 }}>
            <div style={{
              background: "rgba(255,255,255,0.03)",
              backdropFilter: "blur(10px)",
              border: "1px solid rgba(255,255,255,0.07)",
              borderRadius: 20, padding: "20px 22px", marginBottom: 16,
            }}>
              <p style={{ color: "rgba(255,255,255,0.6)", fontSize: 14, lineHeight: 1.7, margin: 0 }}>{t.welcome}</p>
            </div>
            <p style={{ fontSize: 12, color: "rgba(255,255,255,0.3)", marginBottom: 10, letterSpacing: "0.05em", textTransform: "uppercase" }}>{t.frequent}</p>
            <div style={{ display: "flex", flexWrap: "wrap", gap: 8 }}>
              {t.quick.map((q, i) => (
                <button key={i} onClick={() => sendMessage(q.text)} style={quickBtn}
                  onMouseEnter={e => { e.currentTarget.style.background = "rgba(123,63,242,0.2)"; e.currentTarget.style.borderColor = "rgba(123,63,242,0.5)"; e.currentTarget.style.color = "#fff"; }}
                  onMouseLeave={e => { e.currentTarget.style.background = "rgba(255,255,255,0.04)"; e.currentTarget.style.borderColor = "rgba(255,255,255,0.1)"; e.currentTarget.style.color = "rgba(255,255,255,0.75)"; }}
                >
                  <span>{q.icon}</span><span>{q.text}</span>
                </button>
              ))}
            </div>
          </div>
        )}

        {messages.map((msg, i) => (
          <div key={i} style={{ display: "flex", justifyContent: msg.role === "user" ? "flex-end" : "flex-start", alignItems: "flex-end", gap: 10 }}>
            {msg.role === "assistant" && (
              <div style={avatarStyle}>🛍️</div>
            )}
            <div style={{ maxWidth: "78%", position: "relative" }}>
              <div style={{
                padding: "13px 17px",
                borderRadius: msg.role === "user" ? "18px 18px 4px 18px" : "18px 18px 18px 4px",
                background: msg.role === "user" ? "linear-gradient(135deg,#7b3ff2,#4f8ef7)" : "rgba(255,255,255,0.06)",
                backdropFilter: msg.role === "assistant" ? "blur(10px)" : "none",
                border: msg.role === "assistant" ? "1px solid rgba(255,255,255,0.08)" : "none",
                color: "#fff", fontSize: 14, lineHeight: 1.7, whiteSpace: "pre-wrap",
                boxShadow: msg.role === "user" ? "0 4px 24px rgba(123,63,242,0.35)" : "none",
              }}>{msg.content}</div>
              {/* Action buttons for assistant */}
              {msg.role === "assistant" && (
                <div style={{ display: "flex", gap: 6, marginTop: 5 }}>
                  <button onClick={() => copyText(msg.content)} style={microBtn} title="Копировать">📋</button>
                  <button onClick={() => saveFav(msg.content)} style={microBtn} title="В избранное">⭐</button>
                </div>
              )}
            </div>
            {msg.role === "user" && (
              <div style={{ ...avatarStyle, background: "rgba(255,255,255,0.1)" }}>👤</div>
            )}
          </div>
        ))}

        {loading && (
          <div style={{ display: "flex", alignItems: "flex-end", gap: 10 }}>
            <div style={avatarStyle}>🛍️</div>
            <div style={{ background: "rgba(255,255,255,0.06)", backdropFilter: "blur(10px)", border: "1px solid rgba(255,255,255,0.08)", borderRadius: "18px 18px 18px 4px", padding: "14px 18px", display: "flex", gap: 6, alignItems: "center" }}>
              {[0, 1, 2].map(i => (
                <div key={i} style={{ width: 7, height: 7, borderRadius: "50%", background: "linear-gradient(135deg,#c084fc,#60a5fa)", animation: `bounce 1.2s ease-in-out ${i * 0.2}s infinite` }} />
              ))}
            </div>
          </div>
        )}
        <div ref={bottomRef} />
      </div>

      {/* Input */}
      <div style={{ width: "100%", maxWidth: 740, padding: "8px 24px 24px", zIndex: 1, position: "sticky", bottom: 0, background: "linear-gradient(0deg,#0f0c29 60%,transparent)" }}>
        <div style={{ display: "flex", gap: 10, alignItems: "flex-end", background: "rgba(255,255,255,0.06)", backdropFilter: "blur(20px)", border: "1px solid rgba(255,255,255,0.1)", borderRadius: 18, padding: "12px 14px", boxShadow: "0 8px 32px rgba(0,0,0,0.3)" }}>
          <textarea
            ref={textareaRef}
            value={input}
            onChange={e => setInput(e.target.value)}
            onKeyDown={handleKey}
            placeholder={t.placeholder}
            rows={1}
            style={{ flex: 1, background: "none", border: "none", outline: "none", color: "#fff", fontSize: 14, fontFamily: "inherit", resize: "none", lineHeight: 1.6, maxHeight: 120, overflowY: "auto" }}
            onInput={e => { e.target.style.height = "auto"; e.target.style.height = Math.min(e.target.scrollHeight, 120) + "px"; }}
          />
          <button onClick={() => sendMessage()} disabled={!input.trim() || loading} style={{ width: 38, height: 38, borderRadius: 11, flexShrink: 0, background: input.trim() && !loading ? "linear-gradient(135deg,#7b3ff2,#4f8ef7)" : "rgba(255,255,255,0.08)", border: "none", cursor: input.trim() && !loading ? "pointer" : "not-allowed", display: "flex", alignItems: "center", justifyContent: "center", transition: "all 0.25s", boxShadow: input.trim() && !loading ? "0 0 20px rgba(123,63,242,0.5)" : "none" }}>
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none"><path d="M22 2L11 13M22 2L15 22L11 13M22 2L2 9L11 13" stroke="white" strokeWidth="2.2" strokeLinecap="round" strokeLinejoin="round" /></svg>
          </button>
        </div>
        <p style={{ fontSize: 11, color: "rgba(255,255,255,0.2)", textAlign: "center", marginTop: 8, fontFamily: "monospace" }}>{t.hint}</p>
      </div>
    </>
  );

  // ── RENDER ────────────────────────────────────────────────
  return (
    <div style={{ minHeight: "100vh", background: "linear-gradient(135deg,#0f0c29 0%,#1a1040 40%,#24243e 100%)", fontFamily: "'Segoe UI',system-ui,sans-serif", display: "flex", flexDirection: "column", alignItems: "center", position: "relative", overflow: "hidden" }}>
      {/* Orbs */}
      <div style={{ position: "fixed", width: 500, height: 500, borderRadius: "50%", background: "radial-gradient(circle,rgba(120,60,255,0.15) 0%,transparent 70%)", top: -100, left: -100, pointerEvents: "none", zIndex: 0 }} />
      <div style={{ position: "fixed", width: 400, height: 400, borderRadius: "50%", background: "radial-gradient(circle,rgba(60,120,255,0.12) 0%,transparent 70%)", bottom: -80, right: -80, pointerEvents: "none", zIndex: 0 }} />

      {/* Sidebar overlay */}
      {sideOpen && <div onClick={() => setSideOpen(false)} style={{ position: "fixed", inset: 0, background: "rgba(0,0,0,0.5)", zIndex: 99 }} />}
      <Sidebar />

      {/* Header */}
      <div style={{ width: "100%", maxWidth: 740, padding: "24px 24px 0", zIndex: 1 }}>
        <div style={{ display: "flex", alignItems: "center", gap: 14, background: "rgba(255,255,255,0.04)", backdropFilter: "blur(20px)", border: "1px solid rgba(255,255,255,0.08)", borderRadius: 20, padding: "14px 20px", marginBottom: 16 }}>
          {/* Hamburger */}
          <button onClick={() => setSideOpen(true)} style={{ ...iconBtn, flexShrink: 0 }}>☰</button>
          <div style={{ width: 40, height: 40, borderRadius: 12, flexShrink: 0, background: "linear-gradient(135deg,#7b3ff2,#4f8ef7)", display: "flex", alignItems: "center", justifyContent: "center", boxShadow: "0 0 24px rgba(123,63,242,0.5)", fontSize: 18 }}>🛍️</div>
          <div style={{ flex: 1 }}>
            <div style={{ fontSize: 17, fontWeight: 700, background: "linear-gradient(90deg,#c084fc,#818cf8,#60a5fa)", WebkitBackgroundClip: "text", WebkitTextFillColor: "transparent" }}>{t.title}</div>
            <div style={{ fontSize: 11, color: "rgba(255,255,255,0.4)", marginTop: 1 }}>{t.subtitle}</div>
          </div>
          <div style={{ display: "flex", alignItems: "center", gap: 6 }}>
            <div style={{ width: 7, height: 7, borderRadius: "50%", background: "#4ade80", boxShadow: "0 0 8px #4ade80", animation: "blink 2s ease-in-out infinite" }} />
            <span style={{ fontSize: 11, color: "rgba(255,255,255,0.4)" }}>{t.online}</span>
          </div>
          {/* Lang badge */}
          <button onClick={() => setLang(l => l === "ru" ? "kz" : "ru")} style={{ ...smallBtn, marginLeft: 4 }}>{lang === "ru" ? "ҚАЗ" : "РУС"}</button>
        </div>
      </div>

      {/* Content */}
      {view === "chat" && <ChatView />}
      {view === "history" && <div style={{ width: "100%", maxWidth: 740, zIndex: 1 }}><HistoryView /></div>}
      {view === "favorites" && <div style={{ width: "100%", maxWidth: 740, zIndex: 1 }}><FavoritesView /></div>}
      {view === "tools" && <div style={{ width: "100%", maxWidth: 740, zIndex: 1 }}><ToolsView /></div>}

      {/* Toast */}
      {toast && (
        <div style={{ position: "fixed", bottom: 80, left: "50%", transform: "translateX(-50%)", background: "linear-gradient(135deg,#7b3ff2,#4f8ef7)", color: "#fff", padding: "10px 20px", borderRadius: 12, fontSize: 13, fontWeight: 600, zIndex: 999, boxShadow: "0 4px 20px rgba(123,63,242,0.5)", animation: "fadeIn 0.2s ease" }}>
          {toast}
        </div>
      )}

      <style>{`
        @keyframes bounce { 0%,100%{transform:translateY(0);opacity:.5} 50%{transform:translateY(-5px);opacity:1} }
        @keyframes blink { 0%,100%{opacity:1} 50%{opacity:.4} }
        @keyframes fadeIn { from{opacity:0;transform:translateX(-50%) translateY(10px)} to{opacity:1;transform:translateX(-50%) translateY(0)} }
        *{box-sizing:border-box;margin:0;padding:0}
        ::-webkit-scrollbar{width:4px}
        ::-webkit-scrollbar-track{background:transparent}
        ::-webkit-scrollbar-thumb{background:rgba(123,63,242,.4);border-radius:2px}
        ::placeholder{color:rgba(255,255,255,.25)}
        option{background:#1a1040;color:#fff}
      `}</style>
    </div>
  );
}

// ── STYLES ────────────────────────────────────────────────────
const iconBtn = { background: "rgba(255,255,255,0.07)", border: "1px solid rgba(255,255,255,0.1)", borderRadius: 8, color: "rgba(255,255,255,0.7)", width: 32, height: 32, display: "flex", alignItems: "center", justifyContent: "center", cursor: "pointer", fontSize: 14, fontFamily: "inherit" };
const sideBtn = { width: "100%", display: "flex", alignItems: "center", gap: 10, padding: "9px 10px", borderRadius: 10, border: "1px solid transparent", background: "transparent", color: "rgba(255,255,255,0.7)", fontSize: 13, cursor: "pointer", marginBottom: 2, transition: "all 0.2s", fontFamily: "inherit" };
const sectionLabel = { fontSize: 10, color: "rgba(255,255,255,0.25)", letterSpacing: "0.08em", textTransform: "uppercase", marginBottom: 6, marginTop: 4 };
const quickBtn = { background: "rgba(255,255,255,0.04)", backdropFilter: "blur(10px)", border: "1px solid rgba(255,255,255,0.1)", borderRadius: 12, color: "rgba(255,255,255,0.75)", padding: "8px 14px", fontSize: 13, cursor: "pointer", transition: "all 0.2s", display: "flex", alignItems: "center", gap: 6, fontFamily: "inherit" };
const avatarStyle = { width: 32, height: 32, borderRadius: 10, flexShrink: 0, background: "linear-gradient(135deg,#7b3ff2,#4f8ef7)", display: "flex", alignItems: "center", justifyContent: "center", fontSize: 15, boxShadow: "0 0 14px rgba(123,63,242,0.4)" };
const microBtn = { background: "rgba(255,255,255,0.05)", border: "1px solid rgba(255,255,255,0.08)", borderRadius: 7, color: "rgba(255,255,255,0.5)", padding: "3px 8px", fontSize: 12, cursor: "pointer", fontFamily: "inherit", transition: "all 0.2s" };
const smallBtn = { background: "rgba(123,63,242,0.15)", border: "1px solid rgba(123,63,242,0.3)", borderRadius: 8, color: "#c084fc", padding: "5px 10px", fontSize: 12, fontWeight: 600, cursor: "pointer", fontFamily: "inherit" };
const contentArea = { padding: "16px 24px 80px" };
const viewTitle = { fontSize: 18, fontWeight: 700, color: "#fff", marginBottom: 16 };
const emptyText = { color: "rgba(255,255,255,0.3)", fontSize: 14 };
const historyCard = { width: "100%", display: "flex", justifyContent: "space-between", alignItems: "center", padding: "12px 14px", background: "rgba(255,255,255,0.04)", border: "1px solid rgba(255,255,255,0.07)", borderRadius: 12, cursor: "pointer", marginBottom: 8, fontFamily: "inherit", transition: "all 0.2s" };
const favCard = { background: "rgba(255,255,255,0.04)", border: "1px solid rgba(255,255,255,0.07)", borderRadius: 14, padding: "14px 16px", marginBottom: 10 };
const toolCard = { background: "rgba(255,255,255,0.04)", border: "1px solid rgba(255,255,255,0.07)", borderRadius: 16, padding: "18px 20px", marginBottom: 12 };
const toolTitle = { color: "#c084fc", fontWeight: 700, fontSize: 15, marginBottom: 14 };
const inputLabel = { display: "block", color: "rgba(255,255,255,0.5)", fontSize: 12, marginBottom: 6 };
const toolInput = { width: "100%", background: "rgba(255,255,255,0.06)", border: "1px solid rgba(255,255,255,0.1)", borderRadius: 10, color: "#fff", padding: "10px 12px", fontSize: 14, outline: "none", fontFamily: "inherit", marginBottom: 12 };
const primaryBtn = { width: "100%", padding: "11px", background: "linear-gradient(135deg,#7b3ff2,#4f8ef7)", border: "none", borderRadius: 12, color: "#fff", fontSize: 14, fontWeight: 600, cursor: "pointer", fontFamily: "inherit", boxShadow: "0 0 20px rgba(123,63,242,0.3)" };
const resultBox = { flex: 1, background: "rgba(255,255,255,0.04)", border: "1px solid rgba(248,113,113,0.2)", borderRadius: 12, padding: "12px 14px", display: "flex", flexDirection: "column", gap: 4 };
const resultLabel = { color: "rgba(255,255,255,0.4)", fontSize: 11 };
const resultValue = { color: "#f87171", fontSize: 18, fontWeight: 700 };
