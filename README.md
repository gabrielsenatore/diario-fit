# Diário — dieta, treino, peso e gasto calórico

Aplicativo pessoal de registro diário (alimentação, musculação, atividades de tênis, peso e balanço calórico).
Funciona 100% no navegador, sem servidor e sem login. Os dados ficam salvos **apenas no seu dispositivo**
(`localStorage`), e podem ser exportados em JSON/CSV dentro do próprio app (Ajustes → Dados e privacidade).

## Arquivos

| Arquivo | O que é |
| --- | --- |
| `Registro Diario.dc.html` | **O aplicativo inteiro** — layout no topo, lógica (cálculos, banco inicial, persistência) no `<script>` do fim do arquivo |
| `index.html` | Porta de entrada (redireciona para o arquivo acima) — é o que o GitHub Pages abre |
| `support.js` | Runtime que renderiza o componente |
| `_ds/broadsheet-*/` | Estilos e tokens visuais (tipografia, cores, espaçamento) |

Uma única fonte de verdade: para mudar qualquer coisa do app, edite `Registro Diario.dc.html`.

## Rodar no seu computador

Abra `index.html` no navegador (duplo clique já funciona). Para testar como site,
dentro da pasta rode `python3 -m http.server 8000` e acesse `http://localhost:8000`.

## Salvar no GitHub (linha de comando)

1. Crie um repositório vazio em https://github.com/new — por exemplo `diario-fit`
   (pode ser **privado**; o GitHub Pages de repositório privado exige conta paga, então use **público** se quiser o site).
2. Na pasta deste projeto:

```bash
git init
git add .
git commit -m "Diário: primeira versão"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/diario-fit.git
git push -u origin main
```

3. Depois de qualquer alteração:

```bash
git add .
git commit -m "ajuste na meta de proteína"
git push
```

## Publicar como site (GitHub Pages)

No repositório: **Settings → Pages → Source: Deploy from a branch → Branch: `main` / `/ (root)` → Save**.
Em cerca de um minuto o app fica em `https://SEU-USUARIO.github.io/diario-fit/`.

No iPhone, abra esse endereço no Safari e use **Compartilhar → Adicionar à Tela de Início**:
ele passa a abrir em tela cheia, como um aplicativo.

## Sem linha de comando (upload pelo navegador)

No repositório vazio: **Add file → Upload files**, arraste **todos** os arquivos e a pasta `_ds`
mantendo a estrutura, e confirme (*Commit changes*). Depois ative o Pages como acima.

## Sobre os seus dados

- Ficam no navegador do aparelho onde você registrou — **não** são enviados ao GitHub nem a nenhum servidor.
- Publicar o app não publica seus registros. Cada dispositivo tem os seus.
- Backup: Ajustes → **Exportar JSON**. Restaurar: Ajustes → **Importar backup**.
- Limpar os dados do navegador apaga os registros: exporte de vez em quando.

## Limitação do Apple Health

Um app em navegador não acessa o HealthKit. Por isso as calorias ativas, passos e calorias de treino
são digitadas em 4 campos no **Registro rápido**. Nada é simulado. Os dados de atividade ficam isolados
em `days[].acts`, prontos para receber, no futuro, app nativo, Atalhos da Apple, importação de arquivo ou API.
