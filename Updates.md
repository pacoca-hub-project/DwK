# 1.0.0:
adicionou M.l (micro.launcher)
versões:
extreme (3kb)
lean (12kb)
balanced (17kb)
handy (17kb)
usable (20kb)
documentação:
Pacote:        m.l  (activity m.l.A)
Tipo:          Launcher (tela inicial) minimalista
Categorias:    MAIN + HOME + DEFAULT + LAUNCHER
minSdk:        29 (Android 10)
Rede:          nenhuma permissão de internet
Manifest:      vmSafeMode=true, hardwareAccelerated=false
Lista apps:    todos os que têm ícone de launcher,
               em ordem alfabética
Idioma:        português
ATENÇÃO:       todos usam o mesmo pacote "m.l".
               Só um pode ficar instalado por vez
               (instalar outro substitui ou exige
               desinstalar o anterior).

== 1) m__1_.apk  (versão base, 3,3 KB) ==
Permissões:    nenhuma
Assinatura:    só v2 (sem META-INF)
Faz:
- Lista de nomes de apps com campo "Buscar"
- Toque no app = abre
- Filtra enquanto digita
Ao sair da tela (onStop):
- apaga cache e code-cache
- chama clearApplicationUserData() (apaga os
  dados do próprio launcher)
- encerra o processo
Não tem: desinstalar, ícones, menu, tutorial

== 2) m_l_lean__1_.apk  (12,6 KB) ==
Permissão:     REQUEST_DELETE_PACKAGES
Assinatura:    v1+v2+v3
Herda tudo da base e adiciona:
- Toque longo = pede desinstalar (ACTION_DELETE,
  direto, sem menu nem confirmação própria)
- Dica da busca: "Buscar (segure p/ desinstalar)"
- Atualiza a lista sozinho ao instalar ou
  remover app (PACKAGE_ADDED/REMOVED)
Auto-limpeza ao sair: igual à base
Sem ícones, sem menu, sem tutorial

== 3) m_l_balanced__1_.apk  (12,6 KB) ==
Permissão:     REQUEST_DELETE_PACKAGES
Herda o lean e adiciona:
- Ícones dos apps ao lado do nome (adapter
  próprio com ImageView + TextView)
- Busca sem distinção de acentos e maiúsculas
  (normalização NFD)
- Carrega a lista em thread de fundo
- Animação de fade nos itens
- Toque longo abre menu com:
  "Informações do app" (tela de detalhes do
  Android) e "Desinstalar"
Auto-limpeza ao sair: cache + dados próprios
(mesma lógica da base, conforme o bytecode)

== 4) m_l_handy__1_.apk  (16,7 KB) ==
Permissão:     REQUEST_DELETE_PACKAGES
Herda o balanced e adiciona:
- Relógio (HH:mm) e data por extenso
  ("EEEE, d 'de' MMMM"), fonte sans-serif-light
- Tutorial "Como usar" na 1ª abertura
  (guarda em SharedPreferences que já viu)
- Animação de entrada e efeito de "apertar"
  (escala) ao tocar num item
- Detecta app de sistema: avisa "App do
  sistema: o Android não permite desinstalar."
- Avisos (Toast) quando falha abrir info ou
  desinstalar
- Botão Voltar desativado na tela inicial
Auto-limpeza ao sair (sempre ligada):
- apaga cache, code-cache, files e databases
- encerra o processo
- NÃO usa clearApplicationUserData()

== 5) m_l_usable__1_.apk  (20,8 KB, mais completo) ==
Permissão:     REQUEST_DELETE_PACKAGES
Herda o handy e adiciona:
- Botão "Menu ⋮" no canto superior direito:
  "Ver tutorial", liga/desliga auto-limpeza,
  "Sobre" ("Launcher minimalista com limpeza
  automática.")
- Auto-limpeza OPCIONAL (padrão: desligada).
  Ao ligar pede confirmação: "Permitir
  auto-limpeza?" (Permitir / Agora não)
- Ao sair da tela:
  · sempre apaga cache e code-cache
  · se a auto-limpeza estiver ligada, apaga
    também files e databases e encerra
  · seus outros apps e dados não são tocados
- Tutorial em passos (Próximo / Pular / OK)
- Menu por toque longo: Abrir, Informações do
  app, Desinstalar
- Confirmação própria antes de desinstalar
  ("Desinstalar X?"); o Android ainda pede a
  confirmação final
- Contador de apps ("N de M apps")
- Enter na busca abre o primeiro resultado
- Voltar limpa a busca se houver texto
- Rolagem rápida (fast scroll)
- Mensagem "Nenhum app encontrado" quando vazio

== RESUMO COMPARATIVO ==
Recurso            base lean bal  handy usable
Lista + busca       X    X    X    X     X
Desinstalar         -    X    X    X     X
Ícones              -    -    X    X     X
Info do app         -    -    X    X     X
Busca s/ acento     -    -    X    X     X
Relógio/data        -    -    -    X     X
Tutorial            -    -    -    X     X
Aviso app sistema   -    -    -    X     X
Auto-limpeza        fixa fixa fixa fixa opcional
Menu ⋮ / config     -    -    -    -     X
Confirmar remoção   -    -    -    -     X

Ordem de evolução: base < lean < balanced
< handy < usable

# 1.0.1:
adicionou M.b (micro.browser)
versões:
extreme (3kb)
lean (17kb)
balanced (21kb)
handy (25kb)
usable (29kb)
documentação:
Pacote:        m.b (extreme), m.b.lean, m.b.balanced,
               m.b.handy, m.b.usable  (activity m.b.A)
Tipo:          Navegador minimalista (WebView)
Categorias:    MAIN + LAUNCHER (handy e usable também
               aceitam links http/https)
minSdk:        29 (Android 10) / targetSdk 34
Rede:          INTERNET (única permissão)
Manifest:      usesCleartextTraffic=true (aceita http),
               allowBackup=false (menos o extreme)
Busca:         texto com espaço ou sem ponto vira
               busca no Google; senão abre o endereço
               (adiciona https://)
Idioma:        português
NOTA:          cada versão tem pacote próprio, então
               podem ficar instaladas juntas (todas
               aparecem com o nome "m.b").

== 1) browser_mini__4___1_.apk  (extreme, 3,0 KB) ==
Permissão:     INTERNET
Assinatura:    só v2 (sem META-INF), sem ícone
Faz:
- Barra de endereço/busca ("Buscar") + WebView
- JavaScript e armazenamento DOM ligados
- Links abrem dentro do app
- Voltar = volta página; sem histórico, fecha
Ao sair da tela (onStop):
- chama clearApplicationUserData() e apaga tudo
  do app, sempre, sem exceção
Não tem: downloads, progresso, ícone, favoritos,
histórico, menu, abas, tutorial

== 2) m_b_4_lean__1_.apk  (lean, 16,8 KB) ==
Pacote:        m.b.lean
Assinatura:    v1+v2+v3, com ícone
Herda o extreme e adiciona:
- Barra de progresso do carregamento
- Barra mostra a URL atual e seleciona tudo ao
  tocar
- Downloads pelo gerenciador do Android, na pasta
  Downloads (envia cookies e User-Agent), com
  aviso "Baixando: ..."
- Links externos (intent:, etc.) abrem outro app
- Zoom por pinça, página ajustada à tela
- Avisos: "Não foi possível abrir o link" e
  "Não foi possível baixar este arquivo"
Ao sair: igual ao extreme (clearApplicationUserData),
mas NÃO apaga ao sair para abrir um link externo ou
baixar (flag "busy")
Sem favoritos, menu, abas ou tutorial

== 3) m_b_3_balanced__1_.apk  (balanced, 20,9 KB) ==
Pacote:        m.b.balanced
Herda o lean e adiciona:
- Barra inferior ◀ ▶ 🔄 🏠
- Menu ⋮ com:
  · Favoritos (adicionar/remover, segure para
    remover, "Limpar tudo", busca na lista sem
    distinguir acentos)
  · Compartilhar página
  · Modo desktop (troca o User-Agent; lembra)
  · Limpar dados agora
- Ao sair NÃO apaga mais o app todo. Limpa só o
  navegador: cookies, dados dos sites, cache,
  senhas http e formulários. Favoritos ficam.
- Mesma proteção "busy" para links externos
  e downloads

== 4) m_b_2_handy__1_.apk  (handy, 25,0 KB) ==
Pacote:        m.b.handy
Herda o balanced e adiciona:
- Pode ser navegador padrão (abre links
  http/https de outros apps; janela única,
  launchMode singleTask)
- Histórico
- Buscar na página (barra com ▲ ▼ ✕)
- Tamanho do texto (%, lembra, padrão 100)
- Tutorial "Como usar" na 1ª abertura
- Limpeza ao sair (cookies, cache e dados dos
  sites). Favoritos e histórico ficam.

== 5) m_b_1_usable__1_.apk  (usable, 29,1 KB, completo) ==
Pacote:        m.b.usable
Herda o handy e adiciona:
- Abas: botão [n] lista as abas abertas; "Nova
  aba", "Fechar aba", "Fechar atual"; links que
  abrem em nova janela viram abas
- Bloqueador de anúncios e rastreadores
  (~34 domínios: doubleclick, googlesyndication,
  criteo, taboola, google-analytics etc.), liga
  e desliga no menu
- Liga/desliga JavaScript
- Auto-limpeza OPCIONAL. Pede confirmação:
  "Permitir auto-limpeza?" (Permitir / Agora não)
- Vídeo em tela cheia
- Envio de arquivos em sites (seletor de arquivo)
- Tutorial em passos (Próximo / Pular / OK)
- "Sobre": "Navegador leve em WebView. Sem
  contas, sem anúncios e sem coleta de dados
  pelo app."
- Botão Voltar inteligente: sai da tela cheia →
  fecha a busca na página → volta página → fecha
  aba → sai do app
- Lembra: modo desktop, texto, JS, bloqueador,
  auto-limpeza

== RESUMO COMPARATIVO ==
Recurso            ext  lean bal  handy usable
Barra + WebView     X    X    X    X     X
Progresso/ícone     -    X    X    X     X
Downloads           -    X    X    X     X
Links externos      -    X    X    X     X
Favoritos           -    -    X    X     X
Compartilhar        -    -    X    X     X
Modo desktop        -    -    X    X     X
Barra ◀ ▶ 🔄 🏠      -    -    X    X     X
Histórico           -    -    -    X     X
Buscar na página    -    -    -    X     X
Tamanho do texto    -    -    -    X     X
Navegador padrão    -    -    -    X     X
Tutorial            -    -    -    X     X
Abas                -    -    -    -     X
Bloqueio anúncios   -    -    -    -     X
Liga/desliga JS     -    -    -    -     X
Tela cheia/upload   -    -    -    -     X
Limpeza ao sair   total total nav  nav  opcional
(total = apaga todo o app; nav = só dados
do navegador)

Ordem de evolução: extreme < lean < balanced
< handy < usable
