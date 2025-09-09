/*
Personal Website (Single-file React component)
Tech: React + Tailwind CSS + Neumorphism styling
*/

import React, { useState } from 'react';

const PROJECTS = [
  {
    id: 1,
    title: 'Product Clipping Path for Fashion Brand',
    category: 'Clipping Path',
    description: 'Removed background, added white backdrop, and consistent alignment for 200+ products.',
    image: 'https://images.unsplash.com/photo-1519681393784-d120267933ba?auto=format&fit=crop&w=1200&q=60'
  },
  {
    id: 2,
    title: 'Jewelry Retouching',
    category: 'Retouch',
    description: 'Dust removal, shine enhancement, and reflection control for catalog images.',
    image: 'https://images.unsplash.com/photo-1526178613759-8f1b9b5d3a6b?auto=format&fit=crop&w=1200&q=60'
  },
  {
    id: 3,
    title: 'Natural Shadow for Furniture',
    category: 'Natural Shadow',
    description: 'Added realistic shadows to make ecommerce product images look grounded.',
    image: 'https://images.unsplash.com/photo-1515169067869-5387ec356754?auto=format&fit=crop&w=1200&q=60'
  },
  {
    id: 4,
    title: 'Bulk Image Resizing for Marketplace',
    category: 'Image Resizing',
    description: 'Optimized 500+ images for Amazon and eBay listings with uniform size and clarity.',
    image: 'https://images.unsplash.com/photo-1542744173-8e7e53415bb0?auto=format&fit=crop&w=1200&q=60'
  }
];

const POSTS = [
  {
    id: 1,
    title: 'Why Clipping Path is Essential for Ecommerce Success',
    excerpt: 'Manual clipping path ensures clean product images that attract buyers.',
    date: '2025-08-20',
    content: `In ecommerce, presentation is everything. A precise clipping path ensures clean edges, consistent backgrounds, and professional product listings that build customer trust.`,
    cover: 'https://images.unsplash.com/photo-1587825140708-dfaf72ae4b04?auto=format&fit=crop&w=1200&q=60'
  },
  {
    id: 2,
    title: 'Natural Shadow: The Secret to Realistic Product Photos',
    excerpt: 'Shadows make products look grounded and authentic, not like floating cutouts.',
    date: '2025-07-15',
    content: `A natural shadow adds depth and realism. It helps products appear more appealing and trustworthy by giving them a grounded look.`,
    cover: 'https://images.unsplash.com/photo-1602524814537-1e3e1a0f4b88?auto=format&fit=crop&w=1200&q=60'
  },
  {
    id: 3,
    title: 'How Consistent Image Sizing Boosts Online Store Conversions',
    excerpt: 'Uniform sizes improve user experience and trust, leading to more sales.',
    date: '2025-06-10',
    content: `Consistency in product images creates a smooth shopping experience. Buyers stay engaged longer and convert more when all images look balanced and professional.`,
    cover: 'https://images.unsplash.com/photo-1503602642458-232111445657?auto=format&fit=crop&w=1200&q=60'
  }
];

export default function App() {
  const [activeProject, setActiveProject] = useState(null);
  const [activePost, setActivePost] = useState(null);
  const [menuOpen, setMenuOpen] = useState(false);

  return (
    <div className="min-h-screen bg-[#e6eef7] font-sans text-gray-800">
      <div className="max-w-5xl mx-auto px-6 py-12">
        {/* Header */}
        <header className="flex items-center justify-between mb-10">
          <div className="flex items-center gap-4">
            <div className="w-12 h-12 rounded-full flex items-center justify-center bg-[#e6eef7] shadow-neu-inset text-lg font-bold">MK</div>
            <div>
              <h1 className="text-xl font-semibold">Mrinal Kanti</h1>
              <p className="text-sm text-gray-600">Clipping Path & Photo Editing Expert</p>
            </div>
          </div>

          <nav className="hidden md:flex items-center gap-4">
            <a href="#home" className="px-4 py-2 rounded-full shadow-neu-sm">Home</a>
            <a href="#portfolio" className="px-4 py-2 rounded-full shadow-neu-sm">Portfolio</a>
            <a href="#blog" className="px-4 py-2 rounded-full shadow-neu-sm">Blog</a>
            <a href="#contact" className="px-4 py-2 rounded-full shadow-neu-sm">Contact</a>
          </nav>

          <button className="md:hidden px-3 py-2 rounded-md shadow-neu-sm" onClick={() => setMenuOpen(!menuOpen)}>
            ☰
          </button>
        </header>

        {menuOpen && (
          <div className="md:hidden mb-6 flex flex-col gap-3">
            <a href="#home" className="px-4 py-2 rounded-full shadow-neu-sm">Home</a>
            <a href="#portfolio" className="px-4 py-2 rounded-full shadow-neu-sm">Portfolio</a>
            <a href="#blog" className="px-4 py-2 rounded-full shadow-neu-sm">Blog</a>
            <a href="#contact" className="px-4 py-2 rounded-full shadow-neu-sm">Contact</a>
          </div>
        )}

        {/* Hero */}
        <section id="home" className="mb-12 grid md:grid-cols-2 gap-8 items-center">
          <div>
            <h2 className="text-4xl font-extrabold mb-4">Hi, I’m Mrinal — I make product photos sell.</h2>
            <p className="text-gray-700 mb-6">I specialize in clipping path, retouching, natural shadows, and bulk image editing for ecommerce. Below you’ll find selected projects and my articles about photography & editing.</p>
            <div className="flex gap-4">
              <a href="#portfolio" className="px-6 py-3 rounded-full shadow-neu-sm">View Portfolio</a>
              <a href="#blog" className="px-6 py-3 rounded-full shadow-neu-outline">Read Blog</a>
            </div>
          </div>

          <div className="p-6 rounded-2xl shadow-neu-lg bg-[#e6eef7]">
            <img src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f?auto=format&fit=crop&w=900&q=60" alt="hero" className="w-full rounded-xl object-cover h-64" />
          </div>
        </section>

        {/* About */}
        <section id="about" className="mb-12">
          <div className="p-6 rounded-2xl shadow-neu-lg bg-[#e6eef7]">
            <h3 className="text-2xl font-semibold mb-3">About Me</h3>
            <p className="text-gray-700">I’m <strong>Mrinal Kanti</strong>, a professional in clipping path, natural shadow, image resizing, and high-end photo retouching. For years, I’ve been helping ecommerce brands and photographers achieve professional product presentation that increases sales. My mission is simple: deliver high-quality edits, fast turnaround, and consistent results.</p>
          </div>
        </section>

        {/* Portfolio */}
        <section id="portfolio" className="mb-12">
          <h3 className="text-2xl font-semibold mb-6">Selected Work</h3>
          <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
            {PROJECTS.map(p => (
              <article key={p.id} className="p-4 rounded-2xl bg-[#e6eef7] shadow-neu-card cursor-pointer" onClick={() => setActiveProject(p)}>
                <div className="rounded-xl overflow-hidden mb-4">
                  <img src={p.image} alt={p.title} className="w-full h-40 object-cover" />
                </div>
                <h4 className="font-semibold">{p.title}</h4>
                <p className="text-sm text-gray-600">{p.category}</p>
              </article>
            ))}
          </div>
        </section>

        {/* Blog */}
        <section id="blog" className="mb-12">
          <h3 className="text-2xl font-semibold mb-6">Blog</h3>
          <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
            {POSTS.map(post => (
              <article key={post.id} className="p-4 rounded-2xl bg-[#e6eef7] shadow-neu-card">
                <div className="flex gap-4">
                  <img src={post.cover} alt={post.title} className="w-28 h-20 object-cover rounded-md" />
                  <div>
                    <h4 className="font-semibold">{post.title}</h4>
                    <p className="text-sm text-gray-600">{post.excerpt}</p>
                    <div className="mt-2 flex gap-2">
                      <button className="px-3 py-1 rounded-full shadow-neu-sm text-sm" onClick={() => setActivePost(post)}>Read</button>
                      <span className="text-xs text-gray-500 self-center">{post.date}</span>
                    </div>
                  </div>
                </div>
              </article>
            ))}
          </div>
        </section>

        {/* Contact */}
        <section id="contact" className="mb-12">
          <h3 className="text-2xl font-semibold mb-4">Contact</h3>
          <div className="p-6 rounded-2xl shadow-neu-lg bg-[#e6eef7]">
            <form onSubmit={(e) => { e.preventDefault(); alert('Message sent (demo) — replace with real backend)'); e.target.reset(); }}>
              <div className="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
                <input required placeholder="Your name" className="p-3 rounded-xl shadow-neu-input" />
                <input required placeholder="Your email" type="email" className="p-3 rounded-xl shadow-neu-input" />
              </div>
              <textarea required placeholder="Message" className="w-full p-3 rounded-xl shadow-neu-input mb-4" rows={5}></textarea>
              <div className="flex gap-4 flex-wrap">
                <button type="submit" className="px-6 py-3 rounded-full shadow-neu-sm">Send Message</button>
                <a href="mailto:info@patheditprovider.com" className="px-6 py-3 rounded-full shadow-neu-outline">Email Me</a>
                <a href="tel:+8801XXXXXXXXX" className="px-6 py-3 rounded-full shadow-neu-outline">Call Me</a>
                <a href="https://linkedin.com/in/mrinal-kanti" className="px-6 py-3 rounded-full shadow-neu-outline">LinkedIn</a>
              </div>
            </form>
          </div>
        </section>

        <footer className="mt-12 text-center text-sm text-gray-600">© {new Date().getFullYear()} Mrinal Kanti</footer>
      </div>

      {/* Project Modal */}
      {activeProject && (
        <div className="fixed inset-0 z-50 flex items-center justify-center p-6">
          <div className="absolute inset-0 bg-black/40" onClick={() => setActiveProject(null)}></div>
          <div className="relative max-w-3xl w-full bg-[#e6eef7] rounded-2xl p-6 shadow-neu-lg z-10">
            <button onClick={() => setActiveProject(null)} className="absolute right-4 top-4 text-gray-700">✕</button>
            <img src={activeProject.image} alt="project" className="w-full h-64 object-cover rounded-xl mb-4" />
            <h4 className="text-xl font-semibold mb-2">{activeProject.title}</h4>
            <p className="text-gray-700 mb-2">{activeProject.description}</p>
            <p className="text-sm text-gray-500">Category: {activeProject.category}</p>
          </div>
        </div>
      )}

      {/* Post Modal */}
      {activePost && (
        <div className="fixed inset-0 z-50 flex items-center justify-center p-6">
          <div className="absolute inset-0 bg-black/40" onClick={() => setActivePost(null)}></div>
          <div className="relative max-w-3xl w-full bg-[#e6eef7] rounded-2xl p-6 shadow-neu-lg z-10">
            <button onClick={() => setActivePost(null)} className="absolute right-4 top-4 text-gray-700">✕</button>
            <img src={activePost.cover} alt="post" className="w-full h-64 object-cover rounded-xl mb-4" />
            <h4 className="text-2xl font-semibold mb-2">{activePost.title}</h4>
            <p className="text-sm text-gray-500 mb-4">{activePost.date}</p>
            <div className="prose max-w-none whitespace-pre-line">{activePost.content}</div>
          </div>
        </div>
      )}

      <style>{`
        .shadow-neu-sm{ box-shadow: 6px 6px 12px rgba(144,164,174,0.18), -6px -6px 12px rgba(255,255,255,0.7); }
        .shadow-neu-lg{ box-shadow: 14px 14px 28px rgba(144,164,174,0.18), -14px -14px 28px rgba(255,255,255,0.7); }
        .shadow-neu-inset{ box-shadow: inset 6px 6px 12px rgba(144,164,174,0.18), inset -6px -6px 12px rgba(255,255,255,0.7); }
        .shadow-neu-card{ box-shadow: 10px 10px 20px rgba(144,164,174,0.12), -8px -8px 16px rgba(255,255,255,0.7); }
        .shadow-neu-input{ box-shadow: inset 8px 8px 16px rgba(144,164,174,0.12), inset -6px -6px 12px rgba(255,255,255,0.7); }
        .shadow-neu-outline{ border:1px solid rgba(0,0,0,0.04); box-shadow: 6px 6px 12px rgba(144,164,174,0.06), -6px -6px 12px rgba(255,255,255,0.7); }
        .prose p{ color: #374151; }
      `}</style>
    </div>
  );
}
