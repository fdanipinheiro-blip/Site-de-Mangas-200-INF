
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Banca da Manga | Frutas Frescas por R$ 3,00</title>
  
  <!-- Fontes Google -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,600;800&family=Figtree:wght@400;500;600;700&display=swap" rel="stylesheet" />
  
  <!-- Tailwind CSS via CDN -->
  <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4.2.4"></script>
  
  <style>
    body { font-family: "Figtree", sans-serif; }
    h1, h2, h3, .font-heading { font-family: "Bricolage Grotesque", sans-serif; }
  </style>
</head>
<body class="bg-[#FFFDF7] text-neutral-900 antialiased selection:bg-amber-200">

  <!-- Top Banner Promocional -->
  <div class="bg-amber-500 text-white text-xs sm:text-sm font-semibold py-2 px-4 text-center tracking-wide">
    🥭 Mangas selecionadas e doces no ponto por apenas R$ 3,00 a unidade! Entrega ou retirada.
  </div>

  <!-- Cabeçalho de Navegação -->
  <header class="sticky top-0 z-40 bg-[#FFFDF7]/90 backdrop-blur-md border-b border-amber-100">
    <div class="max-w-6xl mx-auto px-4 h-16 flex items-center justify-between">
      <div class="flex items-center gap-2">
        <span class="text-2xl">🥭</span>
        <span class="text-xl font-extrabold text-neutral-900 tracking-tight font-heading">Banca da Manga</span>
      </div>
      <nav class="hidden md:flex items-center gap-6 text-sm font-medium text-neutral-600">
        <a href="#produtos" class="hover:text-amber-600 transition-colors">Produtos</a>
        <a href="#como-funciona" class="hover:text-amber-600 transition-colors">Como Comprar</a>
        <a href="#faq" class="hover:text-amber-600 transition-colors">Dúvidas</a>
      </nav>
      <a href="#produtos" class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-amber-500 hover:bg-amber-600 text-white text-sm font-semibold transition-all shadow-sm shadow-amber-200">
        Pedir Agora
      </a>
    </div>
  </header>

  <!-- Hero Section -->
  <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-28">
    <div class="max-w-6xl mx-auto px-4 grid lg:grid-cols-2 gap-12 items-center">
      <div>
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs font-bold uppercase tracking-wider mb-6">
          ✨ Direto do produtor
        </div>
        <h1 class="text-4xl sm:text-6xl font-black text-neutral-900 leading-[1.05] tracking-tight font-heading">
          Sua manga favorita, <span class="text-amber-600">sem pesar no bolso.</span>
        </h1>
        <p class="mt-6 text-lg text-neutral-600 leading-relaxed max-w-lg">
          Mangas frescas, aromáticas e no ponto certo por <strong class="text-neutral-900 font-bold">R$ 3,00 cada</strong>. Perfeitas para comer in natura, preparar sucos ou sobremesas.
        </p>
        <div class="mt-8 flex flex-wrap gap-4">
          <a href="#produtos" class="px-7 py-3.5 rounded-xl bg-amber-500 hover:bg-amber-600 text-white font-bold text-base transition-all shadow-lg shadow-amber-200">
            Escolher minhas mangas
          </a>
          <a href="#como-funciona" class="px-7 py-3.5 rounded-xl border border-neutral-300 hover:bg-neutral-100 text-neutral-800 font-semibold text-base transition-all">
            Como funciona
          </a>
        </div>
        <div class="mt-8 flex items-center gap-6 text-sm text-neutral-500 font-medium">
          <div class="flex items-center gap-1.5"><span class="text-emerald-600 font-bold">✓</span> Fruta fresca</div>
          <div class="flex items-center gap-1.5"><span class="text-emerald-600 font-bold">✓</span> R$ 3,00 a unidade</div>
          <div class="flex items-center gap-1.5"><span class="text-emerald-600 font-bold">✓</span> Entrega ou Retirada</div>
        </div>
      </div>

      <div class="relative">
        <div class="absolute -inset-4 bg-gradient-to-tr from-amber-200 to-orange-100 rounded-3xl blur-2xl opacity-60"></div>
        <div class="relative rounded-3xl overflow-hidden border border-amber-200/60 shadow-2xl bg-white">
          <img src="https://images.unsplash.com/photo-1553279768-865429fa0078?auto=format&fit=crop&w=1000&q=80" alt="Mangas frescas suculentas" class="w-full h-80 sm:h-96 object-cover" />
          <div class="p-5 flex items-center justify-between bg-amber-50/80 border-t border-amber-100">
            <div>
              <p class="text-xs uppercase font-bold text-amber-800 tracking-wider">Manga Tommy / Palmer</p>
              <p class="text-lg font-bold text-neutral-900 font-heading">Fruta selecionada no ponto</p>
            </div>
            <div class="text-right">
              <span class="text-2xl font-black text-amber-600 font-heading">R$ 3,00</span>
              <span class="text-xs text-neutral-500 block">/ unidade</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Simulador de Compra Interativo -->
  <section id="produtos" class="py-16 bg-white border-y border-neutral-200/60">
    <div class="max-w-4xl mx-auto px-4 text-center">
      <h2 class="text-3xl sm:text-4xl font-extrabold text-neutral-900 font-heading">Faça seu Pedido</h2>
      <p class="mt-3 text-neutral-600">Selecione quantas mangas deseja e acompanhe o subtotal na hora.</p>

      <div class="mt-10 p-6 sm:p-8 rounded-2xl bg-amber-50/60 border border-amber-200 max-w-xl mx-auto text-left shadow-sm">
        <div class="flex items-center gap-4">
          <img src="https://images.unsplash.com/photo-1553279768-865429fa0078?auto=format&fit=crop&w=200&q=80" alt="Manga" class="w-20 h-20 rounded-xl object-cover border border-amber-200" />
          <div>
            <h3 class="text-xl font-bold text-neutral-900 font-heading">Manga Fresca Selecionada</h3>
            <p class="text-sm text-neutral-600">R$ 3,00 por unidade</p>
          </div>
        </div>

        <hr class="my-6 border-amber-200/60" />

        <div class="flex items-center justify-between">
          <span class="text-sm font-semibold text-neutral-700">Quantidade:</span>
          <div class="flex items-center gap-3">
            <button id="btn-minus" class="w-9 h-9 rounded-lg bg-white border border-neutral-300 font-bold text-neutral-700 hover:bg-neutral-100 flex items-center justify-center transition-colors">−</button>
            <span id="qty-display" class="w-8 text-center font-bold text-lg text-neutral-900 font-heading">1</span>
            <button id="btn-plus" class="w-9 h-9 rounded-lg bg-white border border-neutral-300 font-bold text-neutral-700 hover:bg-neutral-100 flex items-center justify-center transition-colors">+</button>
          </div>
        </div>

        <div class="mt-6 p-4 rounded-xl bg-white border border-amber-100 flex items-center justify-between">
          <div>
            <span class="text-xs text-neutral-500 uppercase font-semibold">Subtotal</span>
            <p id="total-display" class="text-2xl font-black text-amber-600 font-heading">R$ 3,00</p>
          </div>
          <button onclick="alert('Pedido de ' + currentQty + ' manga(s) selecionado!')" class="px-6 py-3 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-sm transition-colors shadow-sm">
            Colocar na Sacola
          </button>
        </div>
      </div>
    </div>
  </section>

  <!-- Como Funciona -->
  <section id="como-funciona" class="py-16 max-w-6xl mx-auto px-4">
    <div class="text-center max-w-2xl mx-auto">
      <h2 class="text-3xl font-extrabold text-neutral-900 font-heading">Como Funciona</h2>
      <p class="mt-3 text-neutral-600">Simples, rápido e transparente do início ao fim.</p>
    </div>
    <div class="mt-12 grid sm:grid-cols-3 gap-8">
      <div class="p-6 rounded-2xl bg-white border border-neutral-200/80 shadow-sm text-center">
        <div class="w-12 h-12 rounded-xl bg-amber-100 text-amber-700 flex items-center justify-center text-xl font-bold mx-auto mb-4 font-heading">1</div>
        <h3 class="text-lg font-bold text-neutral-900 font-heading">Escolha a Quantidade</h3>
        <p class="mt-2 text-sm text-neutral-600">Adicione quantas mangas quiser na sua sacola.</p>
      </div>
      <div class="p-6 rounded-2xl bg-white border border-neutral-200/80 shadow-sm text-center">
        <div class="w-12 h-12 rounded-xl bg-amber-100 text-amber-700 flex items-center justify-center text-xl font-bold mx-auto mb-4 font-heading">2</div>
        <h3 class="text-lg font-bold text-neutral-900 font-heading">Pague com Segurança</h3>
        <p class="mt-2 text-sm text-neutral-600">Finalize o pedido com toda a segurança do checkout Shopify.</p>
      </div>
      <div class="p-6 rounded-2xl bg-white border border-neutral-200/80 shadow-sm text-center">
        <div class="w-12 h-12 rounded-xl bg-amber-100 text-amber-700 flex items-center justify-center text-xl font-bold mx-auto mb-4 font-heading">3</div>
        <h3 class="text-lg font-bold text-neutral-900 font-heading">Receba ou Retire</h3>
        <p class="mt-2 text-sm text-neutral-600">Escolha entre entrega no seu endereço ou retirada no ponto de apoio.</p>
      </div>
    </div>
  </section>

  <!-- FAQ -->
  <section id="faq" class="py-16 bg-amber-50/50 border-t border-amber-100">
    <div class="max-w-3xl mx-auto px-4">
      <h2 class="text-3xl font-extrabold text-center text-neutral-900 font-heading">Dúvidas Frequentes</h2>
      <div class="mt-8 space-y-4">
        <details class="p-4 rounded-xl bg-white border border-amber-100 shadow-sm group">
          <summary class="font-bold text-neutral-900 cursor-pointer list-none flex justify-between items-center">
            Quanto custa cada manga?
            <span class="text-amber-500 font-bold group-open:rotate-180 transition-transform">▼</span>
          </summary>
          <p class="mt-3 text-sm text-neutral-600">Cada manga custa R$ 3,00. O subtotal é calculado na hora conforme a quantidade selecionada.</p>
        </details>
        <details class="p-4 rounded-xl bg-white border border-amber-100 shadow-sm group">
          <summary class="font-bold text-neutral-900 cursor-pointer list-none flex justify-between items-center">
            Como funcionam a entrega e retirada?
            <span class="text-amber-500 font-bold group-open:rotate-180 transition-transform">▼</span>
          </summary>
          <p class="mt-3 text-sm text-neutral-600">Você escolhe a modalidade durante o checkout antes de efetuar o pagamento.</p>
        </details>
      </div>
    </div>
  </section>

  <!-- Rodapé -->
  <footer class="py-10 bg-neutral-900 text-neutral-400 text-sm text-center">
    <p class="font-medium text-neutral-300">🥭 Banca da Manga — Mangas frescas pelo melhor preço</p>
    <p class="mt-2 text-xs text-neutral-500">Desenvolvido com carinho para oferecer a melhor fruta da estação.</p>
  </footer>

  <!-- Script do Contador e Cálculo -->
  <script>
    let currentQty = 1;
    const unitPrice = 3.0;
    const qtyDisplay = document.getElementById("qty-display");
    const totalDisplay = document.getElementById("total-display");

    document.getElementById("btn-plus").addEventListener("click", () => {
      currentQty++;
      updateTotal();
    });

    document.getElementById("btn-minus").addEventListener("click", () => {
      if (currentQty > 1) {
        currentQty--;
        updateTotal();
      }
    });

    function updateTotal() {
      qtyDisplay.textContent = currentQty;
      const total = (currentQty * unitPrice).toFixed(2).replace(".", ",");
      totalDisplay.textContent = "R$ " + total;
    }
  </script>
</body>
</html>
# Site-de-Mangas-200-INF