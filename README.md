import { useState, useEffect, useRef } from "react";
import { PieChart, Pie, Cell, Tooltip, ResponsiveContainer, BarChart, Bar, XAxis, YAxis } from "recharts";

const INCOME_CATEGORIES = ["給与", "副業", "投資", "その他収入"];
const EXPENSE_CATEGORIES = ["食費", "住居費", "光熱費", "交通費", "医療費", "教育費", "娯楽費", "被服費", "通信費", "日用品", "外食費", "その他支出"];
const CATEGORY_COLORS = ["#e07b54","#e0a854","#d4e054","#54e07b","#54c2e0","#5480e0","#9754e0","#e054c2","#e05466","#a8e054","#54e0c2","#e09954"];

const STORAGE_KEY = "kakeibo_data_v1";

function loadData() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    return raw ? JSON.parse(raw) : [];
  } catch { return []; }
}

function saveData(data) {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
}

function formatYen(n) {
  return "¥" + Number(n).toLocaleString("ja-JP");
}

function getMonthKey(date) {
  return date.slice(0, 7);
}

export default function Kakeibo() {
  const [records, setRecords] = useState(() => loadData());
  const [tab, setTab] = useState("home");
  const [form, setForm] = useState({ type: "expense", category: "食費", amount: "", memo: "", date: new Date().toISOString().slice(0, 10) });
  const [filterMonth, setFilterMonth] = useState(new Date().toISOString().slice(0, 7));
  const [chat, setChat] = useState([{ role: "assistant", content: "こんにちは！家計簿AIアシスタントです。支出の傾向や節約アドバイスなど、何でも聞いてください😊" }]);
  const [chatInput, setChatInput] = useState("");
  const [chatLoading, setChatLoading] = useState(false);
  const chatEndRef = useRef(null);

  useEffect(() => { saveData(records); }, [records]);
  useEffect(() => { chatEndRef.current?.scrollIntoView({ behavior: "smooth" }); }, [chat]);

  const monthRecords = records.filter(r => getMonthKey(r.date) === filterMonth);
  const totalIncome = monthRecords.filter(r => r.type === "income").reduce((s, r) => s + r.amount, 0);
  const totalExpense = monthRecords.filter(r => r.type === "expense").reduce((s, r) => s + r.amount, 0);
  const balance = totalIncome - totalExpense;

  const expenseByCategory = EXPENSE_CATEGORIES.map((cat, i) => ({
    name: cat,
    value: monthRecords.filter(r => r.type === "expense" && r.category === cat).reduce((s, r) => s + r.amount, 0),
    color: CATEGORY_COLORS[i]
  })).filter(c => c.value > 0);

  // Monthly summary for bar chart
  const monthKeys = [...new Set(records.map(r => getMonthKey(r.date)))].sort().slice(-6);
  const barData = monthKeys.map(m => ({
    month: m.slice(5) + "月",
    収入: records.filter(r => r.type === "income" && getMonthKey(r.date) === m).reduce((s, r) => s + r.amount, 0),
    支出: records.filter(r => r.type === "expense" && getMonthKey(r.date) === m).reduce((s, r) => s + r.amount, 0),
  }));

  function addRecord() {
    if (!form.amount || isNaN(form.amount) || Number(form.amount) <= 0) return;
    const rec = { id: Date.now(), ...form, amount: Number(form.amount) };
    setRecords(prev => [rec, ...prev]);
    setForm(f => ({ ...f, amount: "", memo: "" }));
  }

  function deleteRecord(id) {
    setRecords(prev => prev.filter(r => r.id !== id));
  }

  async function sendChat() {
    if (!chatInput.trim() || chatLoading) return;
    const userMsg = chatInput.trim();
    setChatInput("");
    setChat(prev => [...prev, { role: "user", content: userMsg }]);
    setChatLoading(true);

    const summary = {
      month: filterMonth,
      totalIncome,
      totalExpense,
      balance,
      expenseByCategory: expenseByCategory.map(c => ({ category: c.name, amount: c.value })),
      recentRecords: records.slice(0, 20).map(r => ({ date: r.date, type: r.type === "income" ? "収入" : "支出", category: r.category, amount: r.amount, memo: r.memo }))
    };

    const systemPrompt = `あなたは家計簿AIアシスタントです。ユーザーの家計データを分析し、日本語で丁寧にアドバイスします。
現在の家計データ:
${JSON.stringify(summary, null, 2)}
具体的な数字を使って、わかりやすく回答してください。`;

    try {
      const res = await fetch("https://api.anthropic.com/v1/messages", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          model: "claude-sonnet-4-20250514",
          max_tokens: 1000,
          system: systemPrompt,
          messages: [
            ...chat.filter(m => m.role !== "assistant" || chat.indexOf(m) > 0).map(m => ({ role: m.role, content: m.content })),
            { role: "user", content: userMsg }
          ]
        })
      });
      const data = await res.json();
      const reply = data.content?.map(b => b.text || "").join("") || "エラーが発生しました。";
      setChat(prev => [...prev, { role: "assistant", content: reply }]);
    } catch {
      setChat(prev => [...prev, { role: "assistant", content: "通信エラーが発生しました。もう一度お試しください。" }]);
    }
    setChatLoading(false);
  }

  const cats = form.type === "income" ? INCOME_CATEGORIES : EXPENSE_CATEGORIES;

  return (
    <div style={{ fontFamily: "'Noto Sans JP', sans-serif", minHeight: "100vh", background: "#f7f5f0", color: "#2c2c2c" }}>
      <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@300;400;500;700&family=Shippori+Mincho:wght@400;700&display=swap" rel="stylesheet" />

      {/* Header */}
      <div style={{ background: "#2c2c2c", color: "#f7f5f0", padding: "16px 20px", display: "flex", alignItems: "center", justifyContent: "space-between" }}>
        <div style={{ fontFamily: "'Shippori Mincho', serif", fontSize: 22, letterSpacing: 4 }}>家計簿</div>
        <div style={{ fontSize: 13, color: "#aaa" }}>KAKEIBO</div>
      </div>

      {/* Tabs */}
      <div style={{ display: "flex", background: "#fff", borderBottom: "1px solid #e8e4de" }}>
        {[["home","概要"],["add","記録"],["list","一覧"],["chat","AI分析"]].map(([key,label]) => (
          <button key={key} onClick={() => setTab(key)} style={{
            flex: 1, padding: "12px 0", border: "none", background: "none", cursor: "pointer",
            fontFamily: "'Noto Sans JP', sans-serif", fontSize: 13, fontWeight: tab === key ? 700 : 400,
            color: tab === key ? "#c0633a" : "#888",
            borderBottom: tab === key ? "2px solid #c0633a" : "2px solid transparent",
            transition: "all 0.2s"
          }}>{label}</button>
        ))}
      </div>

      <div style={{ padding: "20px 16px", maxWidth: 520, margin: "0 auto" }}>

        {/* Month selector */}
        {tab !== "chat" && (
          <div style={{ display: "flex", alignItems: "center", gap: 10, marginBottom: 20 }}>
            <input type="month" value={filterMonth} onChange={e => setFilterMonth(e.target.value)}
              style={{ flex: 1, padding: "8px 12px", border: "1px solid #ddd", borderRadius: 8, fontSize: 14, background: "#fff", color: "#2c2c2c" }} />
          </div>
        )}

        {/* HOME TAB */}
        {tab === "home" && (
          <div style={{ display: "flex", flexDirection: "column", gap: 16 }}>
            {/* Balance cards */}
            <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr 1fr", gap: 10 }}>
              {[
                { label: "収入", value: totalIncome, color: "#3a8a5c" },
                { label: "支出", value: totalExpense, color: "#c0633a" },
                { label: "収支", value: balance, color: balance >= 0 ? "#3a8a5c" : "#c0633a" }
              ].map(({ label, value, color }) => (
                <div key={label} style={{ background: "#fff", borderRadius: 12, padding: "14px 10px", textAlign: "center", boxShadow: "0 1px 4px rgba(0,0,0,0.06)" }}>
                  <div style={{ fontSize: 11, color: "#888", marginBottom: 6 }}>{label}</div>
                  <div style={{ fontSize: 15, fontWeight: 700, color }}>{formatYen(value)}</div>
                </div>
              ))}
            </div>

            {/* Pie chart */}
            {expenseByCategory.length > 0 && (
              <div style={{ background: "#fff", borderRadius: 12, padding: 16, boxShadow: "0 1px 4px rgba(0,0,0,0.06)" }}>
                <div style={{ fontSize: 13, fontWeight: 700, marginBottom: 12, color: "#555" }}>支出カテゴリー</div>
                <ResponsiveContainer width="100%" height={180}>
                  <PieChart>
                    <Pie data={expenseByCategory} dataKey="value" nameKey="name" cx="50%" cy="50%" outerRadius={70} innerRadius={40}>
                      {expenseByCategory.map((entry, i) => <Cell key={i} fill={entry.color} />)}
                    </Pie>
                    <Tooltip formatter={v => formatYen(v)} />
                  </PieChart>
                </ResponsiveContainer>
                <div style={{ display: "flex", flexWrap: "wrap", gap: "6px 12px", marginTop: 8 }}>
                  {expenseByCategory.map((c) => (
                    <div key={c.name} style={{ display: "flex", alignItems: "center", gap: 4, fontSize: 11 }}>
                      <div style={{ width: 8, height: 8, borderRadius: "50%", background: c.color }} />
                      <span style={{ color: "#666" }}>{c.name}</span>
                    </div>
                  ))}
                </div>
              </div>
            )}

            {/* Bar chart */}
            {barData.length > 1 && (
              <div style={{ background: "#fff", borderRadius: 12, padding: 16, boxShadow: "0 1px 4px rgba(0,0,0,0.06)" }}>
                <div style={{ fontSize: 13, fontWeight: 700, marginBottom: 12, color: "#555" }}>月別推移</div>
                <ResponsiveContainer width="100%" height={150}>
                  <BarChart data={barData} barCategoryGap="30%">
                    <XAxis dataKey="month" tick={{ fontSize: 11 }} />
                    <YAxis tick={{ fontSize: 10 }} tickFormatter={v => (v/10000)+"万"} />
                    <Tooltip formatter={v => formatYen(v)} />
                    <Bar dataKey="収入" fill="#3a8a5c" radius={[3,3,0,0]} />
                    <Bar dataKey="支出" fill="#c0633a" radius={[3,3,0,0]} />
                  </BarChart>
                </ResponsiveContainer>
              </div>
            )}

            {records.length === 0 && (
              <div style={{ textAlign: "center", color: "#aaa", fontSize: 14, padding: "40px 0" }}>まだ記録がありません。<br />「記録」タブから追加してみましょう！</div>
            )}
          </div>
        )}

        {/* ADD TAB */}
        {tab === "add" && (
          <div style={{ background: "#fff", borderRadius: 14, padding: 20, boxShadow: "0 1px 4px rgba(0,0,0,0.06)", display: "flex", flexDirection: "column", gap: 14 }}>
            <div style={{ display: "flex", gap: 8 }}>
              {[["expense","支出"],["income","収入"]].map(([v,l]) => (
                <button key={v} onClick={() => setForm(f => ({ ...f, type: v, category: v === "income" ? INCOME_CATEGORIES[0] : EXPENSE_CATEGORIES[0] }))}
                  style={{ flex: 1, padding: "10px 0", border: "none", borderRadius: 8, cursor: "pointer", fontWeight: 700, fontSize: 14, fontFamily: "'Noto Sans JP', sans-serif",
                    background: form.type === v ? (v === "expense" ? "#c0633a" : "#3a8a5c") : "#f0ede8", color: form.type === v ? "#fff" : "#666", transition: "all 0.2s" }}>
                  {l}
                </button>
              ))}
            </div>

            <div>
              <label style={{ fontSize: 12, color: "#888", display: "block", marginBottom: 4 }}>日付</label>
              <input type="date" value={form.date} onChange={e => setForm(f => ({ ...f, date: e.target.value }))}
                style={{ width: "100%", padding: "10px 12px", border: "1px solid #e0ddd8", borderRadius: 8, fontSize: 14, background: "#faf9f7", boxSizing: "border-box" }} />
            </div>

            <div>
              <label style={{ fontSize: 12, color: "#888", display: "block", marginBottom: 4 }}>カテゴリー</label>
              <select value={form.category} onChange={e => setForm(f => ({ ...f, category: e.target.value }))}
                style={{ width: "100%", padding: "10px 12px", border: "1px solid #e0ddd8", borderRadius: 8, fontSize: 14, background: "#faf9f7", boxSizing: "border-box" }}>
                {cats.map(c => <option key={c}>{c}</option>)}
              </select>
            </div>

            <div>
              <label style={{ fontSize: 12, color: "#888", display: "block", marginBottom: 4 }}>金額（円）</label>
              <input type="number" placeholder="例: 3500" value={form.amount} onChange={e => setForm(f => ({ ...f, amount: e.target.value }))}
                style={{ width: "100%", padding: "10px 12px", border: "1px solid #e0ddd8", borderRadius: 8, fontSize: 16, background: "#faf9f7", boxSizing: "border-box" }} />
            </div>

            <div>
              <label style={{ fontSize: 12, color: "#888", display: "block", marginBottom: 4 }}>メモ（任意）</label>
              <input type="text" placeholder="例: スーパーで買い物" value={form.memo} onChange={e => setForm(f => ({ ...f, memo: e.target.value }))}
                style={{ width: "100%", padding: "10px 12px", border: "1px solid #e0ddd8", borderRadius: 8, fontSize: 14, background: "#faf9f7", boxSizing: "border-box" }} />
            </div>

            <button onClick={addRecord} style={{
              padding: "13px 0", background: form.type === "expense" ? "#c0633a" : "#3a8a5c", color: "#fff",
              border: "none", borderRadius: 10, fontSize: 16, fontWeight: 700, cursor: "pointer", fontFamily: "'Noto Sans JP', sans-serif"
            }}>追加する</button>
          </div>
        )}

        {/* LIST TAB */}
        {tab === "list" && (
          <div style={{ display: "flex", flexDirection: "column", gap: 8 }}>
            {monthRecords.length === 0 ? (
              <div style={{ textAlign: "center", color: "#aaa", fontSize: 14, padding: "40px 0" }}>この月の記録はありません。</div>
            ) : monthRecords.sort((a,b) => b.date.localeCompare(a.date)).map(r => (
              <div key={r.id} style={{ background: "#fff", borderRadius: 10, padding: "12px 14px", display: "flex", alignItems: "center", gap: 12, boxShadow: "0 1px 3px rgba(0,0,0,0.05)" }}>
                <div style={{ width: 36, height: 36, borderRadius: "50%", background: r.type === "income" ? "#e8f4ee" : "#faeee8", display: "flex", alignItems: "center", justifyContent: "center", fontSize: 16 }}>
                  {r.type === "income" ? "＋" : "－"}
                </div>
                <div style={{ flex: 1, minWidth: 0 }}>
                  <div style={{ fontSize: 13, fontWeight: 700 }}>{r.category}</div>
                  {r.memo && <div style={{ fontSize: 11, color: "#aaa", marginTop: 2, overflow: "hidden", textOverflow: "ellipsis", whiteSpace: "nowrap" }}>{r.memo}</div>}
                  <div style={{ fontSize: 11, color: "#bbb", marginTop: 1 }}>{r.date}</div>
                </div>
                <div style={{ fontWeight: 700, fontSize: 15, color: r.type === "income" ? "#3a8a5c" : "#c0633a", whiteSpace: "nowrap" }}>
                  {r.type === "income" ? "+" : "-"}{formatYen(r.amount)}
                </div>
                <button onClick={() => deleteRecord(r.id)} style={{ border: "none", background: "none", color: "#ccc", cursor: "pointer", fontSize: 16, padding: "0 4px" }}>✕</button>
              </div>
            ))}
          </div>
        )}

        {/* CHAT TAB */}
        {tab === "chat" && (
          <div style={{ display: "flex", flexDirection: "column", height: "calc(100vh - 180px)" }}>
            <div style={{ flex: 1, overflowY: "auto", display: "flex", flexDirection: "column", gap: 12, paddingBottom: 12 }}>
              {chat.map((msg, i) => (
                <div key={i} style={{ display: "flex", justifyContent: msg.role === "user" ? "flex-end" : "flex-start" }}>
                  <div style={{
                    maxWidth: "80%", padding: "10px 14px", borderRadius: msg.role === "user" ? "14px 14px 4px 14px" : "14px 14px 14px 4px",
                    background: msg.role === "user" ? "#c0633a" : "#fff",
                    color: msg.role === "user" ? "#fff" : "#2c2c2c",
                    fontSize: 14, lineHeight: 1.6, boxShadow: "0 1px 3px rgba(0,0,0,0.08)",
                    whiteSpace: "pre-wrap"
                  }}>{msg.content}</div>
                </div>
              ))}
              {chatLoading && (
                <div style={{ display: "flex", justifyContent: "flex-start" }}>
                  <div style={{ background: "#fff", borderRadius: "14px 14px 14px 4px", padding: "10px 16px", boxShadow: "0 1px 3px rgba(0,0,0,0.08)" }}>
                    <span style={{ letterSpacing: 3, color: "#aaa", fontSize: 18 }}>...</span>
                  </div>
                </div>
              )}
              <div ref={chatEndRef} />
            </div>

            <div style={{ display: "flex", gap: 8, paddingTop: 8, borderTop: "1px solid #e8e4de" }}>
              <input value={chatInput} onChange={e => setChatInput(e.target.value)}
                onKeyDown={e => e.key === "Enter" && !e.shiftKey && sendChat()}
                placeholder="質問してみましょう…" disabled={chatLoading}
                style={{ flex: 1, padding: "10px 14px", border: "1px solid #e0ddd8", borderRadius: 10, fontSize: 14, background: "#fff", outline: "none" }} />
              <button onClick={sendChat} disabled={chatLoading || !chatInput.trim()}
                style={{ padding: "10px 18px", background: chatLoading ? "#ddd" : "#c0633a", color: "#fff", border: "none", borderRadius: 10, cursor: chatLoading ? "default" : "pointer", fontSize: 14, fontWeight: 700, fontFamily: "'Noto Sans JP', sans-serif" }}>
                送信
              </button>
            </div>
          </div>
        )}
      </div>
    </div>
  );
}
