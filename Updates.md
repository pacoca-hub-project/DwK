# 1.0.0:
adicionou M.l (micro.launcher)
versões:
extreme (3kb)
lean (12kb)
balanced (17kb)
handy (17kb)
usable (20kb)
documentação:
DOCUMENTAÇÃO – FAMÍLIA m.l (5 APKs)

== BASE COMUM ==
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
