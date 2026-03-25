# Configuração do Workflow - Instagram Carousel Generator

## Visão Geral
Este workflow gera carrosséis para Instagram usando IA e publica automaticamente em duas contas.

---

## 📋 NÓDULOS PARA CONFIGURAR

### 1. Input Assunto (n8n-nodes-base.set)
**O que é:** Define o tema do carrossel

**O que alterar:**
- Campo `assunto`: Edite o texto para o tema desejado
- Exemplo: "Dicas do mundo da Inteligência artificial"

**Como testar:** Execute o nó e verifique se o assunto aparece no output

---

### 2. IA Criar Conteúdo (@n8n/openai-language-model)
**O que é:** Gera o conteúdo dos 5 slides usando ChatGPT

**O que alterar:**
1. **Credencial:**
   - Clique em "Create Credential" ou selecione uma existente
   - Nome: OpenAI API
   - Cole sua API Key da OpenAI (https://platform.openai.com/api-keys)

2. **Modelo:**
   - `gpt-4o` (qualidade superior)
   - `gpt-4o-mini` (mais econômico)

3. **Prompt:** Não precisa alterar - já está configurado

**Como testar:** Execute e verifique se o JSON dos slides é retornado

---

### 3. Gerar Carrossel Canva (n8n-nodes-base.httpRequest)
**O que é:** Cria o design visual do carrossel no Canva

**O que alterar:**
1. **Credencial:**
   - Tipo: Canva API
   - Nome: Canva API
   - Token: Gere em https://www.canva.com/developers/

2. **URL:**
   - `https://api.canva.com/v1/designs`

3. **Template ID:**
   - Substitua `carousel-instagram-template-id` pelo ID de um template real do Canva
   - Como obter: Crie um template no Canva → Copie o ID da URL

4. **Body:**
   - Mapeie os slides do output da IA para o formato esperado pelo Canva

**Como testar:** Verifique se o design é criado e retorna URL de download

---

### 4. Download Carrossel (n8n-nodes-base.httpRequest)
**O que é:** Baixa as imagens geradas pelo Canva

**O que alterar:**
- URL: `={{ $response.downloadUrl }}` (automático - vem do nó anterior)

**Como testar:** Verifique se o binário da imagem está no output

---

### 5. Publicar Instagram Conta 1 (n8n-nodes-base.instagram)
**O que é:** Publica o carrossel na primeira conta do Instagram

**O que alterar:**
1. **Credencial:**
   - Tipo: Instagram Business Account API
   - Nome: Instagram Conta 1
   - Conecte com:
     - Facebook App ID
     - Instagram Business Account
     - Token de acesso

2. **Operation:** `createReel` ou `createPost`

3. **Caption:**
   - Edite o texto e hashtags conforme desejado
   - Exemplo: `{{ $input.first().json.assunto }}\n\n#ia #inteligenciaartificial #dicas`

4. **Container ID:** ID do container do Instagram (vem do download)

**Como obter credencial Instagram:**
1. Vá em https://developers.facebook.com/
2. Crie um App
3. Adicione produto "Instagram Graph API"
4. Conecte a conta Business do Instagram
5. Gere o token de acesso

**Como testar:** Execute e verifique se o post aparece no Instagram

---

### 6. Publicar Instagram Conta 2 (n8n-nodes-base.instagram)
**O que é:** Publica o carrossel na segunda conta do Instagram

**O que alterar:**
- **Mesmo que o nó anterior, mas com credencial diferente:**
  - Nome: Instagram Conta 2
  - Conecte com a segunda conta Business do Instagram

**Importante:** Ambas as contas devem ser:
- Contas Business ou Creator
- Conectadas a uma Página do Facebook
- Ter permissões de publicação habilitadas

---

## 🔑 RESUMO DAS CREDENCIAIS NECESSÁRIAS

| Serviço | Onde obter | Tipo no n8n |
|---------|-----------|-------------|
| OpenAI API | https://platform.openai.com/api-keys | openAiApi |
| Canva API | https://www.canva.com/developers/ | canvaApi |
| Instagram Conta 1 | https://developers.facebook.com/ | instagramBusinessAccountApi |
| Instagram Conta 2 | https://developers.facebook.com/ | instagramBusinessAccountApi |

---

## 🚀 PASSO A PASSO PARA IMPORTAR

1. Abra seu n8n
2. Clique em **Workflows** → **Add Workflow**
3. Clique nos três pontos **⋮** no canto superior direito
4. Selecione **Import from File**
5. Escolha o arquivo `n8n-instagram-carrossel.json`
6. Configure as credenciais conforme descrito acima
7. Ative o workflow (toggle **Active**)
8. Teste executando manualmente

---

## ⚠️ TROUBLESHOOTING

### Erro "Authentication failed"
- Verifique se as API keys estão corretas
- Renove os tokens expirados

### Erro "Instagram account not found"
- Confirme que a conta é Business/Creator
- Verifique se está vinculada a uma Página do Facebook

### Erro "Canva template not found"
- Use um template ID válido
- Verifique permissões da API do Canva

### Workflow não executa
- Verifique se está **Active**
- Cheque as conexões entre os nós

---

## 📝 DICAS

1. **Economize créditos OpenAI:** Use `gpt-4o-mini` para testes
2. **Agende posts:** Adicione um nó "Schedule" antes do Input
3. **Webhook:** Substitua o Input por Webhook para receber assuntos externos
4. **Logs:** Adicione nós "Write Binary File" para debug

---

**Documento gerado em:** 2026-03-25
**Workflow:** Instagram Carousel Generator
**Versão:** 1.0
