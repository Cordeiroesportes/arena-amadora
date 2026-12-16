# Esporte IN — pacote v19 (correções priorizadas)

## Arquivos para substituir no GitHub (5)
index.html · style.css · admin-secreto.html · service-worker.js · privacidade.html
(firebase-config.js, manifest.json e os demais NÃO mudam — não mexa neles.)
Antes de subir, renomeie os antigos no repositório (ex.: index-v18.html) para poder voltar atrás.
Depois de subir, no Projeto do Claude: envie os novos e remova os antigos (os de agosto estão desatualizados).
**Faça também:** publicar as regras de `REGRAS-FIREBASE.txt` (senão o "Avise-me" não grava).
Se o celular mostrar a versão antiga: feche e abra o app/aba duas vezes (o cache foi trocado para v19).

---
## Prioridade 1

### 1. Tela Times com erro para visitante
- **Problema:** o banco só deixa quem está logado ler a lista de times; para visitante respondia "permissão negada" e o site mostrava erro.
- **Mudança:** visitante vê uma **prévia pública** (times do ranking + inscritos em torneios, só nome/esporte/cidade/títulos, sem responsável nem contato). Erro de internet de verdade mostra **Tentar novamente**. Sem nenhum time: mensagem amigável + botão para cadastrar o seu.
- **Testar:** abra #times sem login → aviso "Prévia pública", 2 times. Logado: lista completa como antes.
- **Pode quebrar:** nada em outras telas; a lista completa para logados é a mesma.

### 2. Banner de instalar + modal "Qual é o seu esporte?"
- **Mudança:** o modal só aparece na 1ª visita (escolher ou fechar no X grava no aparelho). O banner fica no topo da Home até instalar: o X só **recolhe** numa faixa fina (toque nela para abrir de novo). No iPhone e no Android a explicação aparece no próprio banner (sem pop-up). O modal agora fica abaixo do menu de baixo, então o menu continua tocável.
- **Testar:** abra o site em aba nova → modal; feche; recarregue → não volta. Toque no X do banner → vira faixa fina e continua lá.
- **Atenção:** no navegador de computador o banner só aparece quando o Chrome oferece instalar (como antes).

### 3. Filtros e mensagens
- **Mudança:** filtros com nome visível (Modalidade, Naipe, Categoria, Cidade); linha de resultado ("0 torneios em Sete Lagoas — Futsal", "3 torneios encontrados"); a Home deixou de repetir duas mensagens de "nenhum torneio". Os filtros de Times também ganharam nome.
- **Testar:** em Torneios, digite uma cidade e escolha Futsal.

### 4. "Avise-me quando abrir torneio na minha cidade"
- **Mudança:** quando não há torneio, aparece um formulário curto (cidade, modalidade, e-mail ou WhatsApp, aceite LGPD), sem criar conta. Fica na nova aba **Interessados** do painel admin (ver, filtrar, copiar contatos, apagar). A Política de Privacidade foi atualizada.
- **Segurança/spam:** veja `REGRAS-FIREBASE.txt` (inclui o limite honesto).
- **Depende de você:** publicar as regras. Sem elas o formulário mostra "Não conseguimos registrar agora".

### 5. Cadastro
- **Mudança:** o texto "Li e aceito os Termos…" não é mais cortado na borda; UF começa vazia (antes vinha "AC" sem ninguém escolher). Altura, idade, telefone e os botões de privacidade foram mantidos. O Perfil também ganhou UF vazia quando não preenchida.
- **Testar:** Entrar > Cadastrar, no celular.

### 6. Ranking
- **Mudança:** Home e página Ranking usam a mesma função e o mesmo critério (títulos; empate = ordem alfabética), e a página abre no mesmo esporte da Home. "Regional" só aparece quando há 2+ estados no ranking, e o seletor lista só estados que existem. Legenda (troféu = títulos; estrela = destaque de artilheiro/melhor jogador) e uma frase explicando o cálculo.
- **Observação:** a diferença 2 × 1 vinha dos filtros diferentes entre as telas. Hoje o banco tem só 2 times de Vôlei/MG e 1 atleta.

### 7. Anúncio e aviso legal
- **Mudança:** a faixa de produtos ganhou o rótulo "Anúncio" e, enquanto não há torneio aberto, desce para depois do ranking. A caixa rosa virou uma linha cinza discreta no fim da lista, e a nota "o Esporte IN só divulga…" aparece junto do botão de WhatsApp de cada torneio.

## Prioridade 2

### 8. Como funciona
- Nova página (#como-funciona, também no rodapé) e um resumo na Home, com passo a passo para atleta, técnico e organizador, e "o que é de quem".
- **Confira o texto:** escrevi que criar conta, cadastrar torneio, montar time e ver ranking **são grátis** e que o Esporte IN não recebe dinheiro de inscrição. Corrija se não for isso.

### 9. Prévia pública
- Times: ver item 1. Atletas: visitante vê cartões do ranking (nome, esporte, estado, títulos) — dados que já eram públicos. Técnicos: só um convite (não há dado público de técnicos). Contatos e diretório completo seguem só para logados.

### 10. Confiança
- Nova página **Sobre e contato** (#sobre) com e-mail de contato, números reais (zero aparece como zero) e explicação dos parceiros locais, que foram mantidos.

## Prioridade 3

### 11. Endereços próprios
- Cada tela agora tem título próprio na aba do navegador. Cada torneio tem link (`#torneios?t=…`) e botão **Compartilhar** no detalhe.
- **Limite:** no GitHub Pages não dá para ter endereços "limpos" (/torneios/xyz) sem quebrar o app; por isso usei o `#`. O Google indexa pouco esses links.

### 12. Teste em computador
- Testei em tela de 1280 px: Home, Torneios, Times, Ranking, Cadastro e Como funciona sem rolagem lateral e com o layout correto.

---
## Como testei
77 verificações automáticas num navegador real (celular iPhone/Android e computador) com um Firebase simulado, mais conferência visual das telas. **Não testei com o seu Firebase de verdade** (login, gravação do Avise-me), então teste esses dois no ar.

## O maior problema continua sendo o estoque
Os 6 torneios que existem no banco são todos "Teste"/encerrados. Apague-os pelo painel e cadastre torneios reais — nenhum ajuste de tela substitui isso.
