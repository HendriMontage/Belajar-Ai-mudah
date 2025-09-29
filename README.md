# Belajar-Ai-mudah
import React, { useState } from "react";
import { motion } from "framer-motion";

// Single-file React page for "Belajar AI" portfolio + tutors + AI photo editor gallery
// TailwindCSS required. Paste into a Vite/CRA React project with Tailwind set up.
// NPM: framer-motion is used for subtle animations. shadcn components may be swapped in if preferred.

const tutorsSample = [
  {
    id: 1,
    name: "Ayu Prameswari",
    skill: "AI Fundamentals & Prompting",
    bio: "Tutor berpengalaman di bidang machine learning dan prompt engineering untuk kreator.",
    avatar:
      "https://images.unsplash.com/photo-1544005313-94ddf0286df2?w=800&q=80",
    samples: [
      "https://images.unsplash.com/photo-1503023345310-bd7c1de61c7d?w=1200&q=80",
      "https://images.unsplash.com/photo-1494790108377-be9c29b29330?w=1200&q=80",
    ],
  },
  {
    id: 2,
    name: "Budi Santoso",
    skill: "Image Editing with AI Tools",
    bio: "Spesialis editing foto menggunakan workflow AI (enhance, retouch, style-transfer).",
    avatar:
      "https://images.unsplash.com/photo-1547425260-76bcadfb4f2c?w=800&q=80",
    samples: [
      "https://images.unsplash.com/photo-1515879218367-8466d910aaa4?w=1200&q=80",
      "https://images.unsplash.com/photo-1524504388940-b1c1722653e1?w=1200&q=80",
    ],
  },
  {
    id: 3,
    name: "Citra Anindya",
    skill: "AI Product Design",
    bio: "Mengajarkan bagaimana membangun produk kreatif berbasis AI, dari ide sampai deployment.",
    avatar:
      "https://images.unsplash.com/photo-1545996124-1b8f1dcc51a6?w=800&q=80",
    samples: [
      "https://images.unsplash.com/photo-1506794778202-cad84cf45f1d?w=1200&q=80",
    ],
  },
];

const coursesSample = [
  {
    id: "c1",
    title: "Dasar-dasar AI untuk Pemula",
    length: "4 minggu",
    desc: "Konsep inti AI, ML vs DL, dan cara berpikir untuk membangun projek sederhana.",
  },
  {
    id: "c2",
    title: "Prompt Engineering & Generative AI",
    length: "3 minggu",
    desc: "Teknik membuat prompt efektif untuk model teks dan gambar, praktik langsung.",
  },
  {
    id: "c3",
    title: "AI Photo Editing Workflow",
    length: "2 minggu",
    desc: "Rangkaian langkah edit foto otomatis dan semi-otomatis menggunakan model AI modern.",
  },
];

export default function BelajarAISite() {
  const [query, setQuery] = useState("");
  const [activeTutor, setActiveTutor] = useState(null);
  const [filterSkill, setFilterSkill] = useState("");

  const filteredTutors = tutorsSample.filter((t) => {
    if (!filterSkill) return t.name.toLowerCase().includes(query.toLowerCase());
    return (
      t.name.toLowerCase().includes(query.toLowerCase()) &&
      t.skill.toLowerCase().includes(filterSkill.toLowerCase())
    );
  });

  return (
    <div className="min-h-screen bg-gradient-to-b from-white via-slate-50 to-slate-100 text-slate-800">
      {/* Header */}
      <header className="container mx-auto px-6 py-8 flex items-center justify-between">
        <div className="flex items-center gap-3">
          <div className="w-12 h-12 rounded-lg bg-gradient-to-br from-amber-600 to-amber-400 flex items-center justify-center text-white font-bold">
            AI
          </div>
          <div>
            <h1 className="font-extrabold text-lg">Belajar AI — Studio</h1>
            <p className="text-sm text-slate-600">Kursus · Tutor · Galeri Hasil AI</p>
          </div>
        </div>
        <nav className="hidden md:flex gap-6 items-center text-sm">
          <a href="#courses" className="hover:underline">
            Kursus
          </a>
          <a href="#tutors" className="hover:underline">
            Tutor
          </a>
          <a href="#gallery" className="hover:underline">
            Galeri
          </a>
          <a href="#contact" className="bg-amber-600 text-white px-4 py-2 rounded-lg shadow-sm">Daftar</a>
        </nav>
      </header>

      {/* Hero */}
      <section className="container mx-auto px-6 py-12 grid md:grid-cols-2 gap-8 items-center">
        <div>
          <motion.h2
            initial={{ x: -20, opacity: 0 }}
            animate={{ x: 0, opacity: 1 }}
            transition={{ duration: 0.6 }}
            className="text-3xl md:text-4xl font-extrabold leading-tight"
          >
            Belajar AI dengan Praktik — dari Dasar sampai Hasil Karya
          </motion.h2>
          <p className="mt-4 text-slate-600">
            Kursus singkat, sesi privat dengan tutor, dan galeri karya edit foto yang dibuat
            menggunakan teknik AI modern. Cocok untuk kreator, fotografer, dan developer.
          </p>

          <div className="mt-6 flex gap-3">
            <a
              href="#courses"
              className="inline-block bg-amber-600 text-white px-5 py-3 rounded-lg font-medium shadow"
            >
              Lihat Kursus
            </a>
            <a href="#tutors" className="inline-block px-5 py-3 rounded-lg border border-slate-200">
              Temukan Tutor
            </a>
          </div>

          <div className="mt-8 grid grid-cols-2 md:grid-cols-3 gap-3">
            <Stat label="Tutor" value="3+" />
            <Stat label="Kursus" value="10+" />
            <Stat label="Galeri" value="50+" />
          </div>
        </div>

        <div>
          <div className="rounded-2xl overflow-hidden shadow-lg">
            <img
              src="https://images.unsplash.com/photo-1526378722168-5f3a8fa5d6f1?w=1400&q=80"
              alt="AI editing showcase"
              className="w-full h-80 object-cover"
            />
          </div>
        </div>
      </section>

      {/* Courses */}
      <section id="courses" className="container mx-auto px-6 py-10">
        <h3 className="text-2xl font-bold">Kursus Pilihan</h3>
        <p className="text-slate-600 mt-2">Pilih jalur belajar yang sesuai dengan tujuanmu.</p>

        <div className="mt-6 grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
          {coursesSample.map((c) => (
            <CourseCard key={c.id} course={c} />
          ))}
        </div>
      </section>

      {/* Tutors */}
      <section id="tutors" className="container mx-auto px-6 py-10">
        <div className="flex items-center justify-between">
          <div>
            <h3 className="text-2xl font-bold">Tutor & Mentor</h3>
            <p className="text-slate-600 mt-1">Belajar langsung dari praktisi yang berpengalaman.</p>
          </div>

          <div className="flex gap-3">
            <input
              value={query}
              onChange={(e) => setQuery(e.target.value)}
              placeholder="Cari tutor..."
              className="px-4 py-2 border rounded-lg"
            />
            <select
              value={filterSkill}
              onChange={(e) => setFilterSkill(e.target.value)}
              className="px-4 py-2 border rounded-lg"
            >
              <option value="">Semua Keahlian</option>
              <option value="image">Image</option>
              <option value="product">Product</option>
              <option value="prompt">Prompt</option>
            </select>
          </div>
        </div>

        <div className="mt-6 grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
          {filteredTutors.map((t) => (
            <TutorCard key={t.id} tutor={t} onOpen={() => setActiveTutor(t)} />
          ))}
        </div>
      </section>

      {/* Gallery */}
      <section id="gallery" className="container mx-auto px-6 py-10">
        <h3 className="text-2xl font-bold">Galeri — Hasil Edit AI</h3>
        <p className="text-slate-600 mt-1">Contoh hasil akhir yang dibuat oleh tutor dan peserta.</p>

        <div className="mt-6 grid grid-cols-2 md:grid-cols-4 gap-4">
          {tutorsSample.flatMap((t) =>
            t.samples.map((s, idx) => (
              <div key={`${t.id}-${idx}`} className="rounded-lg overflow-hidden shadow-sm">
                <img src={s} alt={`sample-${t.name}-${idx}`} className="w-full h-40 object-cover" />
              </div>
            ))
          )}
        </div>
      </section>

      {/* Contact / CTA */}
      <section id="contact" className="container mx-auto px-6 py-12">
        <div className="rounded-xl bg-white p-8 shadow">
          <div className="grid md:grid-cols-2 gap-6 items-center">
            <div>
              <h4 className="text-xl font-bold">Mulai Belajar Sekarang</h4>
              <p className="text-slate-600 mt-2">Daftar kursus, booking sesi privat, atau minta demo editing foto.</p>

              <ul className="mt-4 space-y-2 text-sm text-slate-700">
                <li>• Akses materi praktis</li>
                <li>• Sesi 1-on-1 dengan tutor</li>
                <li>• Sertifikat penyelesaian</li>
              </ul>
            </div>

            <form className="space-y-3" onSubmit={(e) => e.preventDefault()}>
              <input className="w-full px-4 py-2 border rounded" placeholder="Nama" />
              <input className="w-full px-4 py-2 border rounded" placeholder="Email" />
              <textarea className="w-full px-4 py-2 border rounded" placeholder="Pesan singkat" />
              <button className="bg-amber-600 text-white px-4 py-2 rounded-lg">Kirim</button>
            </form>
          </div>
        </div>
      </section>

      <footer className="border-t py-6 mt-12">
        <div className="container mx-auto px-6 text-sm text-slate-600 flex items-center justify-between">
          <div>© {new Date().getFullYear()} Belajar AI — Studio</div>
          <div>Built with ❤️ • AI-powered learning</div>
        </div>
      </footer>

      {/* Tutor Modal */}
      {activeTutor && (
        <TutorModal tutor={activeTutor} onClose={() => setActiveTutor(null)} />
      )}
    </div>
  );
}

function Stat({ label, value }) {
  return (
    <div className="bg-white p-4 rounded-lg shadow-sm text-center">
      <div className="text-2xl font-semibold">{value}</div>
      <div className="text-sm text-slate-600">{label}</div>
    </div>
  );
}

function CourseCard({ course }) {
  return (
    <motion.div whileHover={{ y: -4 }} className="bg-white p-6 rounded-xl shadow">
      <h4 className="font-bold">{course.title}</h4>
      <p className="text-slate-600 mt-2 text-sm">{course.desc}</p>
      <div className="mt-4 flex items-center justify-between">
        <div className="text-sm text-slate-600">Durasi: {course.length}</div>
        <a className="text-amber-600 text-sm">Lihat</a>
      </div>
    </motion.div>
  );
}

function TutorCard({ tutor, onOpen }) {
  return (
    <motion.div whileHover={{ scale: 1.01 }} className="bg-white rounded-xl p-5 shadow-sm">
      <div className="flex gap-4 items-center">
        <img src={tutor.avatar} alt={tutor.name} className="w-16 h-16 rounded-lg object-cover" />
        <div>
          <div className="font-semibold">{tutor.name}</div>
          <div className="text-sm text-slate-600">{tutor.skill}</div>
        </div>
      </div>

      <p className="text-sm text-slate-600 mt-4">{tutor.bio}</p>

      <div className="mt-4 flex gap-2 items-center">
        <button onClick={onOpen} className="px-3 py-2 rounded bg-amber-600 text-white text-sm">Lihat</button>
        <button className="px-3 py-2 border rounded text-sm">Booking</button>
      </div>
    </motion.div>
  );
}

function TutorModal({ tutor, onClose }) {
  return (
    <div className="fixed inset-0 z-50 flex items-center justify-center">
      <div onClick={onClose} className="absolute inset-0 bg-black/40" />
      <motion.div
        initial={{ scale: 0.9, opacity: 0 }}
        animate={{ scale: 1, opacity: 1 }}
        className="relative z-10 bg-white rounded-xl shadow-xl w-11/12 md:w-3/4 p-6"
      >
        <div className="flex items-start justify-between">
          <div className="flex items-center gap-4">
            <img src={tutor.avatar} alt={tutor.name} className="w-16 h-16 rounded-lg object-cover" />
            <div>
              <div className="font-bold text-lg">{tutor.name}</div>
              <div className="text-sm text-slate-600">{tutor.skill}</div>
            </div>
          </div>
          <button onClick={onClose} className="text-slate-500">Tutup</button>
        </div>

        <p className="mt-4 text-slate-700">{tutor.bio}</p>

        <div className="mt-6 grid md:grid-cols-3 gap-3">
          {tutor.samples.map((s, i) => (
            <div key={i} className="rounded overflow-hidden">
              <img src={s} className="w-full h-40 object-cover" alt={`sample-${i}`} />
            </div>
          ))}
        </div>

        <div className="mt-6 flex gap-3 justify-end">
          <button className="px-4 py-2 rounded border">Pesan Sesi</button>
          <button className="px-4 py-2 rounded bg-amber-600 text-white">Chat Tutor</button>
        </div>
      </motion.div>
    </div>
  );
}
