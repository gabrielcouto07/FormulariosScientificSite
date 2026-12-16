# Formulários Scientific Dental

A Área da clínica abre em **Suas instalações** e oferece os checklists interativos do Veraview X800 e do Veraviewepocs 3D R100. Cada linha tem as versões PAN/TOMO e PAN/TELE/TOMO. O cliente pode preencher, retomar o rascunho no mesmo navegador e gerar o PDF para assinar.

## Publicar na Vercel

Importe este repositório como um projeto e deixe o diretório raiz no padrão. O `vercel.json` publica a versão estática de `public`, com a Área da clínica na URL inicial. O deploy dispensa variáveis de ambiente.

## Visualizar localmente

Execute na raiz do repositório e abra [localhost:3426](http://localhost:3426/).

```powershell
python -m http.server 3426 --bind 127.0.0.1 --directory public
```

## Atualizar

Os checklists são gerados a partir dos componentes e das regras do portal de instalações. No workspace da Scientific, rode `node gerar.mjs` na pasta `formularios-cliente`. Atualize a pasta `public` deste repositório com o resultado da exportação.
