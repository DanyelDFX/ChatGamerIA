export default function GamerAISite() {
  return (
    <div className="min-h-screen bg-black text-white overflow-hidden relative flex items-center justify-center p-6">
      {/* Fundo Neon */}
      <div className="absolute w-[500px] h-[500px] bg-cyan-400 opacity-20 blur-3xl animate-pulse rounded-full top-[-100px] left-[-100px]" />
      <div className="absolute w-[400px] h-[400px] bg-purple-500 opacity-20 blur-3xl animate-pulse rounded-full bottom-[-100px] right-[-100px]" />

      {/* Card */}
      <div className="relative z-10 w-full max-w-md bg-zinc-900/90 border border-cyan-400 rounded-3xl shadow-2xl shadow-cyan-500/20 p-8 backdrop-blur-xl animate-fade-in">
        <div className="text-center mb-8">
          <h1 className="text-4xl font-bold text-cyan-400 drop-shadow-lg animate-pulse">
            🤖 AI GAMER
          </h1>
          <p className="text-zinc-400 mt-3">
            Entre para conversar com sua IA futurista.
          </p>
        </div>

        {/* Inputs */}
        <div className="space-y-4">
          <input
            type="text"
            placeholder="Usuário"
            className="w-full p-4 rounded-2xl bg-black border border-cyan-500 focus:outline-none focus:ring-2 focus:ring-cyan-400 transition"
          />

          <input
            type="password"
            placeholder="Senha"
            className="w-full p-4 rounded-2xl bg-black border border-cyan-500 focus:outline-none focus:ring-2 focus:ring-cyan-400 transition"
          />

          <button className="w-full p-4 rounded-2xl bg-cyan-400 text-black font-bold text-lg hover:scale-105 hover:shadow-xl hover:shadow-cyan-400/40 transition-all duration-300">
            ENTRAR
          </button>
        </div>

        {/* IA Fake Chat */}
        <div className="mt-8 bg-black/70 border border-zinc-700 rounded-2xl p-4 h-48 overflow-y-auto">
          <div className="mb-4 animate-bounce">
            <span className="text-cyan-400 font-bold">IA:</span>
            <p className="text-zinc-300 mt-1">
              Olá jogador 👾 Como posso ajudar hoje?
            </p>
          </div>

          <div className="text-right">
            <span className="text-purple-400 font-bold">Você:</span>
            <p className="text-zinc-300 mt-1">
              Quero acessar o painel gamer.
            </p>
          </div>
        </div>

        {/* Rodapé */}
        <div className="mt-6 text-center text-zinc-500 text-sm">
          Sistema IA v2.6 • Dark Neon Mode
        </div>
      </div>

      <style>{`
        @keyframes fade-in {
          from {
            opacity: 0;
            transform: translateY(20px);
          }
          to {
            opacity: 1;
            transform: translateY(0);
          }
        }

        .animate-fade-in {
          animation: fade-in 1s ease;
        }
      `}</style>
    </div>
  )
}
