import React, { useState, useEffect } from "react"; import { PieChart, Pie, Cell, Tooltip, Legend, ResponsiveContainer } from "recharts"; import { motion } from 'framer-motion'; import jsPDF from 'jspdf'; import autoTable from 'jspdf-autotable';

// PersonalFinanceDashboardLocalized.jsx // Features: Marathi/Hindi localization, colorful theme, PDF export receipts. // Requires: npm i recharts framer-motion jspdf jspdf-autotable

const CATEGORY_COLORS = { अन्न: "#F44336", भाडे: "#4CAF50", प्रवास: "#FF9800", मनोरंजन: "#9C27B0", वीज: "#03A9F4", खरेदी: "#E91E63", बचत: "#8BC34A", इतर: "#9E9E9E", };

export default function PersonalFinanceDashboardLocalized() { const [expenses, setExpenses] = useState(() => { try { const raw = localStorage.getItem("pf_expenses_v2"); return raw ? JSON.parse(raw) : sampleExpenses(); } catch (e) { return sampleExpenses(); } });

const [form, setForm] = useState({ date: todayISO(), category: "अन्न", amount: "", note: "" }); const [filterMonth, setFilterMonth] = useState(currentMonthKey());

useEffect(() => { localStorage.setItem("pf_expenses_v2", JSON.stringify(expenses)); }, [expenses]);

const addExpense = (e) => { e.preventDefault(); const amt = parseFloat(form.amount); if (!form.date || isNaN(amt) || amt <= 0) return alert("कृपया योग्य तारीख व रक्कम भरा."); const newExp = { id: Date.now(), ...form, amount: amt }; setExpenses((s) => [newExp, ...s]); setForm({ date: todayISO(), category: "अन्न", amount: "", note: "" }); };

const removeExpense = (id) => { if (!confirm("ही नोंद काढून टाकायची आहे का?")) return; setExpenses((s) => s.filter((x) => x.id !== id)); };

const exportPDF = () => { const doc = new jsPDF(); doc.text("खर्च अहवाल (Expense Report)", 14, 15); const headers = [["तारीख", "श्रेणी", "रक्कम (₹)", "नोंद"]]; const data = expenses.map(e => [formatDate(e.date), e.category, e.amount.toFixed(2), e.note]); autoTable(doc, { startY: 25, head: headers, body: data, }); doc.save(Expense_Report_${Date.now()}.pdf); };

const filtered = expenses.filter((e) => (filterMonth ? monthKey(e.date) === filterMonth : true)); const totalsByCategory = Object.entries(groupByCategory(filtered)).map(([k, v]) => ({ name: k, value: v })); const totalSpent = filtered.reduce((s, x) => s + x.amount, 0);

const recommendedHacks = generateHacks(totalSpent, totalsByCategory);

return ( <div className="min-h-screen bg-gradient-to-br from-rose-100 via-pink-50 to-orange-100 p-6"> <div className="max-w-6xl mx-auto"> <motion.header initial={{ y: -20, opacity: 0 }} animate={{ y: 0, opacity: 1 }} className="mb-6"> <div className="flex items-center justify-between"> <div> <h1 className="text-3xl font-extrabold text-pink-700">माझे खर्च व्यवस्थापन</h1> <p className="text-sm text-slate-700">दररोजचा खर्च नोंदवा · विश्लेषण करा · बचत वाढवा</p> </div> <div className="flex gap-2 items-center"> <select value={filterMonth} onChange={(e) => setFilterMonth(e.target.value)} className="border px-3 py-2 rounded"> <option value="">सर्व महिने</option> {monthOptions(expenses).map((m) => ( <option key={m} value={m}>{displayMonth(m)}</option> ))} </select> <button onClick={exportPDF} className="px-4 py-2 rounded bg-pink-600 text-white">PDF डाउनलोड</button> </div> </div> </motion.header>

<main className="grid grid-cols-1 md:grid-cols-3 gap-6">
      <section className="md:col-span-2 space-y-4">
        <Card title="खर्च जोडा">
          <form onSubmit={addExpense} className="grid grid-cols-1 md:grid-cols-4 gap-3 items-end">
            <div>
              <label className="text-xs">तारीख</label>
              <input value={form.date} onChange={(e) => setForm((f) => ({ ...f, date: e.target.value }))} type="date" className="w-full border rounded px-2 py-2" />
            </div>
            <div>
              <label className="text-xs">श्रेणी</label>
              <select value={form.category} onChange={(e) => setForm((f) => ({ ...f, category: e.target.value }))} className="w-full border rounded px-2 py-2">
                {Object.keys(CATEGORY_COLORS).map((c) => (<option key={c}>{c}</option>))}
              </select>
            </div>
            <div>
              <label className="text-xs">रक्कम (₹)</label>
              <input value={form.amount} onChange={(e) => setForm((f) => ({ ...f, amount: e.target.value }))} type="number" step="0.01" placeholder="उदा. २५०" className="w-full border rounded px-2 py-2" />
            </div>
            <div>
              <label className="text-xs">नोंद</label>
              <input value={form.note} onChange={(e) => setForm((f) => ({ ...f, note: e.target.value }))} type="text" className="w-full border rounded px-2 py-2" placeholder="ऐच्छिक" />
            </div>
            <div className="md:col-span-4">
              <button type="submit" className="mt-2 px-4 py-2 rounded bg-pink-500 text-white">जोडा</button>
            </div>
          </form>
        </Card>

        <Card title={`नोंदी (${filtered.length})`}>
          <div className="space-y-2 max-h-64 overflow-auto">
            {filtered.map((t) => (
              <div key={t.id} className="flex items-center justify-between border rounded px-3 py-2 bg-white">
                <div>
                  <div className="text-sm font-medium">{t.category} • {formatDate(t.date)}</div>
                  <div className="text-xs text-slate-500">{t.note}</div>
                </div>
                <div className="text-right">
                  <div className="font-semibold text-rose-600">₹{t.amount.toFixed(2)}</div>
                  <button onClick={() => removeExpense(t.id)} className="text-xs text-red-600 mt-1 underline">हटवा</button>
                </div>
              </div>
            ))}
          </div>
        </Card>

        <Card title="बचतीसाठी टिप्स">
          <ol className="list-decimal pl-5 space-y-2 text-sm text-slate-700">
            {recommendedHacks.map((h, i) => (
              <li key={i}><strong>{h.title}:</strong> {h.detail}</li>
            ))}
          </ol>
        </Card>
      </section>

      <aside className="space-y-4">
        <Card title="एकूण खर्च">
          <div className="text-sm text-slate-600">या कालावधीतील खर्च</div>
          <div className="text-2xl font-bold text-pink-700">₹{totalSpent.toFixed(2)}</div>
        </Card>

        <Card title="श्रेणी नुसार खर्च">
          <div style={{ width: "100%", height: 280 }}>
            {totalsByCategory.length ? (
              <ResponsiveContainer width="100%" height="100%">
                <PieChart>
                  <Pie data={totalsByCategory} dataKey="value" nameKey="name" outerRadius={90} innerRadius={40}>
                    {totalsByCategory.map((entry, index) => (
                      <Cell key={`cell-${index}`} fill={CATEGORY_COLORS[entry.name] || "#8884d8"} />
                    ))}
                  </Pie>
                  <Tooltip formatter={(value) => `₹${value.toFixed(2)}`} />
                  <Legend />
                </PieChart>
              </ResponsiveContainer>
            ) : (
              <div className="text-sm text-slate-500">डेटा उपलब्ध नाही</div>
            )}
          </div>
        </Card>
      </aside>
    </main>
  </div>
</div>

); }

function Card({ title, children }) { return ( <div className="bg-white rounded-2xl shadow-md p-4"> <h3 className="font-semibold mb-2 text-pink-700">{title}</h3> {children} </div> ); }

function sampleExpenses() { return [ { id: 1, date: todayISO(-3), category: "अन्न", amount: 250, note: "दुपारचे जेवण" }, { id: 2, date: todayISO(-10), category: "प्रवास", amount: 70, note: "बस भाडे" }, { id: 3, date: todayISO(-12), category: "भाडे", amount: 8000, note: "ऑक्टोबर महिन्याचे" }, ]; }

function todayISO(offsetDays = 0) { const d = new Date(); d.setDate(d.getDate() + offsetDays); return d.toISOString().slice(0, 10); }

function formatDate(iso) { if (!iso) return ""; const d = new Date(iso); return d.toLocaleDateString('mr-IN'); }

function monthKey(isoDate) { if (!isoDate) return ""; const d = new Date(isoDate); return ${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, "0")}; }

function currentMonthKey() { const d = new Date(); return ${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, "0")}; }

function monthOptions(expenses) { const set = new Set(expenses.map((e) => monthKey(e.date))); return Array.from(set).sort((a, b) => b.localeCompare(a)); }

function displayMonth(key) { const [y, m] = key.split("-"); const date = new Date(Number(y), Number(m) - 1, 1); return date.toLocaleString('mr-IN', { month: "long", year: "numeric" }); }

function groupByCategory(items) { return items.reduce((acc, it) => { acc[it.category] = (acc[it.category] || 0) + (Number(it.amount) || 0); return acc; }, {}); }

function generateHacks(totalSpent, totalsByCategory) { const hacks = []; const biggest = [...totalsByCategory].sort((a, b) => b.value - a.value)[0]; if (biggest) { hacks.push({ title: ${biggest.name} वर जास्त खर्च, detail: ${biggest.name} वर खर्च जास्त आहे, त्यात थोडी बचत करण्याचे मार्ग शोधा. }); } hacks.push({ title: "दररोज थोडी बचत", detail: "दररोज २०-५० रुपये वाचवण्याचा प्रयत्न करा." }); hacks.push({ title: "बचत खात्यात स्वयंचलित हस्तांतरण", detail: "पगाराच्या दुसऱ्या दिवशी काही रक्कम स्वयंचलितपणे हस्तांतरित करा." }); hacks.push({ title: "स्मार्ट खरेदी", detail: "सेल दिवसाची वाट पाहा व किंमत तुलना करा." }); hacks.push({ title: "आपत्कालीन निधी", detail: "१-२ महिन्यांचा खर्च राखीव ठेवा." }); return hacks; }# dailyexpenseTracker.on
