export default function LandingPage() { return ( <div className="min-h-screen bg-white text-gray-800 font-sans"> {/* HERO */} <section className="bg-gradient-to-b from-neutral-100 to-white py-16 px-6"> <div className="flex justify-center mb-10"> <img
src="/mnt/data/a_clean_minimal_elegant_business_logo_on_a_white.png"
alt="Logo Raquel Rodrigues"
className="w-72 md:w-96 object-contain"
/> </div> <div className="max-w-6xl mx-auto grid md:grid-cols-2 gap-10 items-center"> <div> <h1 className="text-5xl md:text-6xl font-light leading-tight mb-6"> Raquel Rodrigues </h1> <h2 className="text-2xl md:text-3xl font-semibold mb-4 text-neutral-700"> Consultora de Vendas </h2> <p className="text-lg leading-relaxed text-neutral-600 mb-8"> Especialista em esquadrias de alumínio e vidros temperados. Atendimento personalizado, projetos modernos e soluções sofisticadas para residências, empresas e ambientes premium. Trabalhamos com qualidade, elegância e acabamento impecável para transformar seu projeto em realidade. </p>

<div className="flex flex-wrap gap-4">
          <button className="bg-black text-white px-8 py-4 rounded-2xl text-lg hover:scale-105 transition">
            Solicitar Orçamento
          </button>

          <button className="border border-black px-8 py-4 rounded-2xl text-lg hover:bg-black hover:text-white transition">
            Falar no WhatsApp
          </button>
        </div>
      </div>

      <div>
        <img
          src="https://images.unsplash.com/photo-1505693416388-ac5ce068fe85?q=80&w=1200&auto=format&fit=crop"
          alt="Esquadrias modernas"
          className="rounded-3xl shadow-2xl w-full h-[500px] object-cover"
        />
      </div>
    </div>
  </section>

  {/* BENEFÍCIOS */}
  <section className="py-20 px-6">
    <div className="max-w-6xl mx-auto text-center">
      <h3 className="text-4xl font-light mb-4">
        Por que escolher nossas esquadrias e vidros?
      </h3>

      <p className="text-neutral-600 mb-14 max-w-2xl mx-auto">
        Trabalhamos com soluções modernas, elegantes e funcionais para transformar sua casa ou empresa.
      </p>

      <div className="grid md:grid-cols-3 gap-8">
        <div className="bg-neutral-50 rounded-3xl p-8 shadow-sm hover:shadow-xl transition">
          <div className="text-5xl mb-4">🏡</div>
          <h4 className="text-2xl font-semibold mb-3">Design Moderno</h4>
          <p className="text-neutral-600 leading-relaxed">
            Esquadrias modernas que proporcionam sofisticação, iluminação natural e valorização do imóvel.
          </p>
        </div>

        <div className="bg-neutral-50 rounded-3xl p-8 shadow-sm hover:shadow-xl transition">
          <div className="text-5xl mb-4">✨</div>
          <h4 className="text-2xl font-semibold mb-3">Alta Qualidade</h4>
          <p className="text-neutral-600 leading-relaxed">
            Perfis de alumínio e vidros temperados de alta qualidade com excelente resistência e acabamento premium.
          </p>
        </div>

        <div className="bg-neutral-50 rounded-3xl p-8 shadow-sm hover:shadow-xl transition">
          <div className="text-5xl mb-4">🤝</div>
          <h4 className="text-2xl font-semibold mb-3">Atendimento Personalizado</h4>
          <p className="text-neutral-600 leading-relaxed">
            Atendimento próximo e personalizado para ajudar você a escolher o melhor para sua casa ou empresa.
          </p>
        </div>
      </div>
    </div>
  </section>

  {/* GALERIA */}
  <section className="bg-neutral-100 py-20 px-6">
    <div className="max-w-6xl mx-auto">
      <div className="text-center mb-12">
        <h3 className="text-4xl font-light mb-4">Projetos com Esquadrias e Vidros Temperados</h3>
        <p className="text-neutral-600">
          Ambientes modernos com esquadrias de alumínio e vidros temperados.
        </p>
      </div>

      <div className="grid md:grid-cols-3 gap-6">
        <img
          src="https://images.unsplash.com/photo-1494526585095-c41746248156?q=80&w=1200&auto=format&fit=crop"
          className="rounded-3xl h-80 object-cover w-full"
        />

        <img
          src="https://images.unsplash.com/photo-1484154218962-a197022b5858?q=80&w=1200&auto=format&fit=crop"
          className="rounded-3xl h-80 object-cover w-full"
        />

        <img
          src="https://images.unsplash.com/photo-1505693416388-ac5ce068fe85?q=80&w=1200&auto=format&fit=crop"
          className="rounded-3xl h-80 object-cover w-full"
        />
      </div>
    </div>
  </section>

  {/* CTA */}
  <section className="py-20 px-6">
    <div className="max-w-4xl mx-auto bg-black text-white rounded-[40px] p-12 text-center shadow-2xl">
      <h3 className="text-4xl font-light mb-6">
        Solicite seu orçamento agora
      </h3>

      <p className="text-lg text-neutral-300 mb-8 leading-relaxed">
        Solicite agora um atendimento personalizado e descubra como transformar seu ambiente com esquadrias modernas e vidros temperados de alta qualidade.
      </p>

      <button className="bg-white text-black px-10 py-4 rounded-2xl text-lg font-semibold hover:scale-105 transition">
        Chamar no WhatsApp
      </button>
    </div>
  </section>

  {/* RODAPÉ */}
  <footer className="border-t border-neutral-200 py-10 px-6 text-center text-neutral-500">
    <h4 className="text-2xl text-black mb-2">Raquel Rodrigues</h4>
    <p>Consultora de Vendas</p>
    <p>Esquadrias de Alumínio | Vidros Temperados</p>
  </footer>
</div>

) }
