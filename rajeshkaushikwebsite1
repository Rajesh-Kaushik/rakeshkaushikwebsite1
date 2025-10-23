// File: src/App.jsx
import React, { useState } from "react";

const translations = {
  en: {
    homeTitle: "Welcome to Divine Kundali",
    subtitle: "Get your Free Vedic Horoscope and Guidance",
    makeKundali: "Make Your Kundali",
    askQuestion: "Ask a Question",
    about: "About Pandit Ji",
    contact: "Contact",
    formTitle: "Enter Your Birth Details",
    name: "Full Name",
    date: "Date of Birth",
    time: "Time of Birth",
    place: "Place of Birth",
    submit: "Generate Kundali",
    contactTitle: "Contact Pandit Ji",
    phone: "Phone",
    whatsapp: "Chat on WhatsApp",
    aboutText:
      "Pandit & Yagik Rajesh Kaushik Ji is a renowned astrologer with 20+ years of experience in Vedic astrology and Kundali analysis.",
  },
  hi: {
    homeTitle: "à¤¦à¤¿à¤µà¤¾à¤‡à¤¨ à¤•à¥à¤‚à¤¡à¤²à¥€ à¤®à¥‡à¤‚ à¤†à¤ªà¤•à¤¾ à¤¸à¥à¤µà¤¾à¤—à¤¤ à¤¹à¥ˆ",
    subtitle: "à¤…à¤ªà¤¨à¥€ à¤¨à¤¿à¤ƒà¤¶à¥à¤²à¥à¤• à¤µà¥ˆà¤¦à¤¿à¤• à¤•à¥à¤‚à¤¡à¤²à¥€ à¤”à¤° à¤®à¤¾à¤°à¥à¤—à¤¦à¤°à¥à¤¶à¤¨ à¤ªà¥à¤°à¤¾à¤ªà¥à¤¤ à¤•à¤°à¥‡à¤‚",
    makeKundali: "à¤…à¤ªà¤¨à¥€ à¤•à¥à¤‚à¤¡à¤²à¥€ à¤¬à¤¨à¤¾à¤à¤‚",
    askQuestion: "à¤ªà¥à¤°à¤¶à¥à¤¨ à¤ªà¥‚à¤›à¥‡à¤‚",
    about: "à¤ªà¤‚à¤¡à¤¿à¤¤ à¤œà¥€ à¤•à¥‡ à¤¬à¤¾à¤°à¥‡ à¤®à¥‡à¤‚",
    contact: "à¤¸à¤‚à¤ªà¤°à¥à¤• à¤•à¤°à¥‡à¤‚",
    formTitle: "à¤…à¤ªà¤¨à¥€ à¤œà¤¨à¥à¤® à¤œà¤¾à¤¨à¤•à¤¾à¤°à¥€ à¤¦à¤°à¥à¤œ à¤•à¤°à¥‡à¤‚",
    name: "à¤ªà¥‚à¤°à¤¾ à¤¨à¤¾à¤®",
    date: "à¤œà¤¨à¥à¤® à¤¤à¤¿à¤¥à¤¿",
    time: "à¤œà¤¨à¥à¤® à¤¸à¤®à¤¯",
    place: "à¤œà¤¨à¥à¤® à¤¸à¥à¤¥à¤¾à¤¨",
    submit: "à¤•à¥à¤‚à¤¡à¤²à¥€ à¤¬à¤¨à¤¾à¤à¤‚",
    contactTitle: "à¤ªà¤‚à¤¡à¤¿à¤¤ à¤œà¥€ à¤¸à¥‡ à¤¸à¤‚à¤ªà¤°à¥à¤• à¤•à¤°à¥‡à¤‚",
    phone: "à¤«à¥‹à¤¨",
    whatsapp: "à¤µà¥à¤¹à¤¾à¤Ÿà¥à¤¸à¤à¤ª à¤ªà¤° à¤šà¥ˆà¤Ÿ à¤•à¤°à¥‡à¤‚",
    aboutText:
      "à¤ªà¤‚à¤¡à¤¿à¤¤ à¤à¤µà¤‚ à¤¯à¤¾à¤œà¤¿à¤• à¤°à¤¾à¤œà¥‡à¤¶ à¤•à¥Œà¤¶à¤¿à¤• à¤œà¥€ à¤à¤• à¤ªà¥à¤°à¤¸à¤¿à¤¦à¥à¤§ à¤œà¥à¤¯à¥‹à¤¤à¤¿à¤·à¤¾à¤šà¤¾à¤°à¥à¤¯ à¤¹à¥ˆà¤‚ à¤œà¤¿à¤¨à¤•à¤¾ 20+ à¤µà¤°à¥à¤·à¥‹à¤‚ à¤•à¤¾ à¤…à¤¨à¥à¤­à¤µ à¤µà¥ˆà¤¦à¤¿à¤• à¤œà¥à¤¯à¥‹à¤¤à¤¿à¤· à¤”à¤° à¤•à¥à¤‚à¤¡à¤²à¥€ à¤µà¤¿à¤¶à¥à¤²à¥‡à¤·à¤£ à¤®à¥‡à¤‚ à¤¹à¥ˆà¥¤",
  },
};

export default function App() {
  const [lang, setLang] = useState("en");
  const t = translations[lang];
  const [formData, setFormData] = useState({
    name: "",
    date: "",
    time: "",
    place: "",
  });

  const handleSubmit = (e) => {
    e.preventDefault();
    alert(
      lang === "en"
        ? `Kundali will be generated soon for ${formData.name}`
        : `${formData.name} à¤•à¥€ à¤•à¥à¤‚à¤¡à¤²à¥€ à¤¶à¥€à¤˜à¥à¤° à¤¹à¥€ à¤¤à¥ˆà¤¯à¤¾à¤° à¤•à¥€ à¤œà¤¾à¤à¤—à¥€`
    );
  };

  const handleChange = (e) =>
    setFormData({ ...formData, [e.target.name]: e.target.value });

  return (
    <div className="min-h-screen bg-gradient-to-br from-purple-100 to-indigo-200 text-gray-800 font-sans">
      <nav className="flex justify-between items-center p-4 bg-indigo-600 text-white">
        <h1 className="font-bold text-xl">ðŸ”® Divine Kundali</h1>
        <div className="flex gap-4 items-center">
          <button onClick={() => setLang(lang === "en" ? "hi" : "en")}>
            {lang === "en" ? "à¤¹à¤¿à¤‚à¤¦à¥€" : "English"}
          </button>
        </div>
      </nav>

      <header className="text-center py-12">
        <h2 className="text-3xl font-bold mb-2">{t.homeTitle}</h2>
        <p className="text-lg">{t.subtitle}</p>
      </header>

      <section className="max-w-md mx-auto bg-white p-6 rounded-2xl shadow-lg">
        <h3 className="text-xl font-semibold mb-4">{t.formTitle}</h3>
        <form onSubmit={handleSubmit} className="flex flex-col gap-3">
          <input
            type="text"
            name="name"
            placeholder={t.name}
            value={formData.name}
            onChange={handleChange}
            required
            className="p-2 border rounded-lg"
          />
          <input
            type="date"
            name="date"
            value={formData.date}
            onChange={handleChange}
            required
            className="p-2 border rounded-lg"
          />
          <input
            type="time"
            name="time"
            value={formData.time}
            onChange={handleChange}
            required
            className="p-2 border rounded-lg"
          />
          <input
            type="text"
            name="place"
            placeholder={t.place}
            value={formData.place}
            onChange={handleChange}
            required
            className="p-2 border rounded-lg"
          />
          <button
            type="submit"
            className="bg-indigo-600 text-white p-2 rounded-lg hover:bg-indigo-700"
          >
            {t.submit}
          </button>
        </form>
      </section>

      <section className="max-w-2xl mx-auto text-center mt-12 p-6 bg-white rounded-2xl shadow-lg">
        <h3 className="text-xl font-semibold mb-4">{t.about}</h3>
        <p className="text-gray-700">{t.aboutText}</p>
      </section>

      <section className="max-w-2xl mx-auto text-center mt-8 p-6 bg-white rounded-2xl shadow-lg mb-8">
        <h3 className="text-xl font-semibold mb-4">{t.contactTitle}</h3>
        <p>
          {t.phone}: <a href="tel:+919927092558">+91 9927092558</a>
        </p>
        <a
          href="https://wa.me/919927092558"
          target="_blank"
          className="inline-block mt-3 bg-green-500 text-white px-4 py-2 rounded-lg"
        >
          {t.whatsapp}
        </a>
      </section>
    </div>
  );
}
