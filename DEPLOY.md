# Deploy no Easypanel

Checklist para subir o site em `https://letsgofar.benitechlab.com`.

## 1. Criar app no Easypanel

- **+ Create Service** → **App**
- **Source**: GitHub → `doni010520/letsgofar-site` → branch `main`
- **Build**: **Dockerfile** (não Nixpacks)
- **Dockerfile path**: `Dockerfile`
- **Port interno**: `80`

## 2. Domínio

- **+ Add Domain** → `letsgofar.benitechlab.com`
- Ativa **HTTPS** (Let's Encrypt automático)

## 3. DNS

No painel do registrador do `benitechlab.com`:

| Tipo | Nome | Valor |
|---|---|---|
| `A` | `letsgofar` | IP da VPS Easypanel |

Aguarda propagação (5–30 min).

## 4. Validação

Abrir no navegador:

- ✅ https://letsgofar.benitechlab.com (cadeado verde)
- ✅ https://letsgofar.benitechlab.com/privacidade.html
- ✅ https://letsgofar.benitechlab.com/termos.html

## 5. Próximo passo (Meta)

Depois que o site estiver no ar, preencher no painel do App em developers.facebook.com → Configurações → Básico:

- **Domínios do aplicativo**: `letsgofar.benitechlab.com`
- **URL da Política de Privacidade**: `https://letsgofar.benitechlab.com/privacidade.html`
- **URL dos Termos de Serviço**: `https://letsgofar.benitechlab.com/termos.html`
