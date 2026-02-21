Objetivos de aprendizagem
Depois de concluir este módulo, você poderá:

Descrever os principais componentes e valores do Serviço de Aplicativo do Azure.
Explicar como o Serviço de Aplicativo do Azure gerencia a autenticação e a autorização.
Identificar métodos para controlar o tráfego de entrada e saída para seu aplicativo Web.
Implantar um aplicativo em contêineres no Serviço de Aplicativo.

# ☁️ Azure App Service (Serviço de Aplicativo) - Resumo AZ-204

O **Azure App Service** é uma plataforma PaaS (Platform as a Service) totalmente gerenciada para hospedar aplicativos Web, APIs RESTful e back-ends móveis.

## 🚀 Principais Características
* **Poliglota:** Suporte nativo para .NET, Java, Node.js, Python e PHP.
* **Multiplataforma:** Hospedagem em ambientes **Windows** ou **Linux**.
* **Abstração de Infra:** Você foca no código; a Microsoft cuida do patching do SO, hardware e rede.

## 📏 Dimensionamento (Scaling)
A escalabilidade é nativa e dividida em dois eixos:
* **Scale Up/Down (Vertical):** Aumentar/diminuir recursos da máquina (CPU, RAM, Disco).
* **Scale Out/In (Horizontal):** Aumentar/diminuir o **número de instâncias** (máquinas) que rodam o app.

## 🐳 Suporte a Contêineres
* Permite rodar contêineres personalizados (Docker).
* Suporte a **Docker Compose** para orquestração de múltiplos contêineres.
* Integração com **Azure Container Registry (ACR)** e **Docker Hub**.

## 🔄 CI/CD e Implantação
* **Integração Nativa:** Azure DevOps, GitHub, Bitbucket, FTP ou Git Local.
* **Sincronização Automática:** O serviço aplica as mudanças assim que o push é detectado no repositório.

## ⚡ Slots de Implantação (Deployment Slots)
* **O que são:** Ambientes de "Staging" com URLs próprias antes da Produção.
* **Vantagem:** Permite testar o código em um ambiente idêntico ao real.
* **Swap:** A troca entre Slot de Staging e Produção é instantânea e com **zero downtime**.
* *Nota: Requer plano Standard ou superior.*

## 🐧 App Service no Linux
* Hospeda apps nativamente em pilhas compatíveis ou via contêineres customizados (**Web App for Containers**).
* **Dica CLI:** Para listar runtimes disponíveis:
    `az webapp list-runtimes --os-type linux`
* **Limitações Importantes:**
    * Não suporta o plano *Shared* (Compartilhado).
    * Latência de disco pode ser maior em imagens internas devido ao uso do Azure Storage para o conteúdo.

## 🔒 Ambiente do Serviço de Aplicativo (ASE)
* **Isolamento Total:** Ambiente dedicado para um único cliente (Single-tenant).
* **Segurança:** Ideal para cargas de trabalho de alta escala que exigem isolamento de rede e segurança máxima.

###
---
###

# 🏗️ Planos do Serviço de Aplicativo do Azure (App Service Plans)

O **Plano do Serviço de Aplicativo** é o coração da execução. Todo aplicativo Web no Azure deve estar vinculado a um plano, que define os recursos de computação disponíveis.

## 🛠️ O que um Plano define?
Ao criar um plano, você determina as especificações do servidor "invisível" que rodará seu código:
* **Região:** Onde os dados residem (Ex: Brasil Sul, Leste dos EUA).
* **Sistema Operacional:** Windows ou Linux.
* **Número de instâncias:** Quantas VMs rodam o app (ex: 1, 3, 10 instâncias).
* **Tamanho da VM:** Capacidade de hardware (ex: P1v3, P2v3).
* **Tipo de Preço:** Determina os recursos disponíveis e o custo.

---

## 💰 Categorias de Tipos de Preço

### 1. Computação Compartilhada (**Free** e **Shared**)
* **Uso:** Apenas para Desenvolvimento e Testes.
* **Recursos:** O app roda na mesma VM que aplicativos de outros clientes.
* **Limitação:** Recebe cotas de CPU e **não permite escalabilidade**.

### 2. Computação Dedicada (**Basic**, **Standard**, **Premium**)
* **Uso:** Produção e cargas de trabalho reais.
* **Recursos:** O app roda em VMs exclusivas do seu plano.
* **Escalabilidade:** Quanto maior a camada, mais instâncias de VM você pode adicionar (Scale Out).

### 3. Isolada (**Isolated** e **IsolatedV2**)
* **Uso:** Ambientes de missão crítica com alta segurança.
* **Recursos:** Roda em VMs e Redes Virtuais (VNets) dedicadas.
* **Diferencial:** Isolamento total de rede e computação.

---

## 📈 Dimensionamento e Performance (Unidade de Escala)

O Plano é a **unidade de escala** do Azure App Service. Isso traz implicações importantes:

* **Compartilhamento total:** Se você tem 5 aplicativos no mesmo plano de 3 instâncias, **todos os 5 apps rodam em cada uma das 3 instâncias**.
* **Consumo de recursos:** Slots de implantação, WebJobs e logs de diagnóstico também consomem CPU e memória dessas mesmas instâncias.
* **Escala conjunta:** Se você configurar o dimensionamento automático para o plano, todos os apps dentro dele serão dimensionados juntos.

---

## 💡 Quando mover um App para um novo Plano? (Isolamento)

Embora colocar vários apps no mesmo plano economize dinheiro, você deve isolar um aplicativo em um novo plano quando:
1. **Uso Intensivo:** O app consome muitos recursos e afeta os outros.
2. **Escala Independente:** Você precisa que apenas um app específico escale horizontalmente.
3. **Geografia:** O app precisa estar em uma região diferente dos outros.
4. **Custo vs. Performance:** Você precisa de recursos de uma camada superior (ex: Slots) apenas para um app específico.

> **Nota de Estudo:** Mudar um app de plano ou alterar o tipo de preço é simples e pode ser feito a qualquer momento para escalar vertical ou horizontalmente.

###
---
###

# 🚀 Implantação no Serviço de Aplicativo (Deployment)

O Azure App Service oferece flexibilidade para pipelines de implantação, suportando desde processos manuais simples até automações complexas de CI/CD.

## 🤖 1. Implantação Automatizada (CI/CD)
Processo repetível para enviar recursos e correções com impacto mínimo ao usuário.
* **Azure DevOps:** Pipeline completo (Build, Test, Release).
* **GitHub:** Integração direta; o push no branch principal (ou de produção) dispara o deploy.
* **Bitbucket:** Suporte para pipelines integrados.

## 🛠️ 2. Implantação Manual
Ideal para testes rápidos ou cenários onde não há um pipeline formal:
* **Git Local:** O App Service fornece uma URL remota. Ao dar um `git push`, o código é implantado.
* **CLI (`az webapp up`):** Comando poderoso que empacota o código e pode até criar o recurso do App Service se ele não existir.
* **Zip Deploy:** Envio de arquivos compactados via `curl` ou ferramentas HTTP.
* **FTP/S:** Método tradicional de transferência de arquivos.

> **⚠️ Nota Técnica:** O **Kudu** é o motor por trás das implantações baseadas em Git e Zip no App Service. Ele gerencia a sincronização de arquivos e os gatilhos.

---

## 🔄 3. Slots de Implantação (Deployment Slots)
* **Estratégia:** Implantar em um slot de "Staging" (preparação) antes de ir para a "Produção".
* **Benefício:** Permite validar o build em um ambiente real.
* **Zero Downtime:** A operação de **Swap** (troca) aquece as instâncias antes de virar a chave, eliminando quedas de serviço.
* **Fluxo Recomendado:** Branches de teste/QA devem ser implantados continuamente em seus respectivos slots.

---

## 🐳 4. Implantação de Contêineres
A automação de contêineres requer passos adicionais para garantir rastreabilidade:
1. **Criar e Marcar (Tag):** Use IDs de commit ou timestamps. **Evite a tag `:latest`** para não perder o controle de qual versão está rodando.
2. **Push para o Registro:** Envie a imagem para o Azure Container Registry (ACR) ou Docker Hub.
3. **Atualização do App Service:** Ao atualizar a marca da imagem nas configurações do App, ele reinicia e puxa a nova versão automaticamente.

---

## 🚛 5. Contêineres Sidecar (Apenas Linux)
Você pode adicionar até **9 contêineres sidecar** ao seu contêiner principal.
* **Conceito:** Serviços extras que rodam junto com o app principal sem estarem acoplados ao mesmo código.
* **Casos de Uso:** Agentes de monitoramento, logging, proxies de rede ou serviços de configuração.
* **Configuração:** Feita através do **Centro de Implantação** no portal.

###
---
###


# 🔐 Autenticação e Autorização no App Service (Easy Auth)

O Azure fornece uma solução de **autenticação integrada** que permite proteger apps e APIs com "zero código", delegando a segurança para a plataforma.

## 🌟 Por que usar a Autenticação Interna?
* **Sem Código:** Não exige SDKs específicos ou alteração na lógica de negócio.
* **Multilinguagem:** Funciona com qualquer stack (.NET, Python, Node, etc.).
* **Provedores Federados:** Integração nativa com Microsoft Entra ID (antigo Azure AD), Google, Facebook, X e GitHub.
* **OpenID Connect:** Suporte para qualquer provedor compatível com o padrão.

---

## ⚙️ Como Funciona (O Middleware)
A autenticação roda como um **middleware** na mesma VM do seu app. No Linux/Containers, ela roda em um contêiner isolado (sidecar).

1. **Intercepção:** Toda requisição HTTP passa pelo middleware antes de chegar ao seu código.
2. **Funções do Middleware:**
    * Valida credenciais e tokens OAuth.
    * Gerencia a sessão.
    * **Injeção de Identidade:** Coloca as informações do usuário nos cabeçalhos (headers) da requisição HTTP para que seu app possa lê-las.

---

## 🔄 Fluxos de Autenticação

### 1. Fluxo do Servidor (Sem SDK)
O App Service gerencia tudo. O usuário é redirecionado para a página de login do provedor.
* **Uso:** Aplicativos baseados em navegador.
* **Endpoint:** `/.auth/login/<provider>`

### 2. Fluxo do Cliente (Com SDK)
O próprio app (mobile ou JS) faz o login via SDK do provedor e envia o token resultante para o Azure validar.
* **Uso:** APIs REST, Azure Functions, Apps Mobile nativos.
* **Cabeçalho de validação:** `X-ZUMO-AUTH`



---

## 🚦 Comportamento de Autorização
Você pode configurar o que acontece quando um usuário **não autenticado** tenta acessar o site:

* **Permitir solicitações anônimas:** O código do seu app decide o que fazer (ideal para sites com áreas públicas e privadas).
* **Exigir autenticação:** * **Navegador:** Redireciona para o login.
    * **Apps/APIs:** Retorna erro `HTTP 401 Unauthorized`.

---

## 📦 Repositório de Tokens (Token Store)
O Azure mantém um cache interno de tokens OAuth associados aos usuários.
* **Acesso:** Seu app pode recuperar esses tokens via variáveis de ambiente ou cabeçalhos HTTP para fazer chamadas em nome do usuário (ex: acessar a API do Google).

## 📝 Diagnóstico
Os logs de autenticação e autorização são integrados aos **Logs do Aplicativo**. Se algo falhar no login, os detalhes estarão lá, facilitando o debug sem precisar colocar `try/catch` no seu código.

###
---
###

# 🌐 Redes no Serviço de Aplicativo (Networking)

Por padrão, apps no Azure são públicos. Recursos de rede permitem controlar quem pode acessar o app (Entrada) e o que o app pode acessar (Saída).

## 🏗️ 1. Tipos de Implantação
* **Multilocatário (Público):** Planos Free, Basic, Standard, Premium. Os recursos de rede são compartilhados entre vários clientes na mesma infraestrutura.
* **Locatário Único (ASE - App Service Environment):** Plano **Isolated**. O serviço roda diretamente dentro da sua própria Rede Virtual (VNet) do Azure. Isolamento total.

## 📥 2. Recursos de Entrada (Inbound)
Controlam quem chega até o seu aplicativo.

| Recurso | Descrição |
| :--- | :--- |
| **Endereço IP atribuído** | Endereço IP dedicado para SSL baseado em IP. |
| **Restrições de Acesso** | Lista de permissão/bloqueio baseada em endereços IP ou tags de serviço. |
| **Pontos de Extremidade de Serviço** | Restringe acesso apenas a sub-redes específicas da sua VNet. |
| **Private Endpoints** | Atribui um IP privado da sua rede interna ao seu app (o app deixa de ter IP público). |

---

## 📤 3. Recursos de Saída (Outbound)
Controlam o que o seu app pode acessar (ex: um banco de dados local ou uma API externa).

| Recurso | Descrição |
| :--- | :--- |
| **Conexões Híbridas** | Acessa recursos em qualquer rede (on-premises ou outras nuvens) via porta 443 sem VPN. |
| **Integração de VNet** | Permite que o app acesse recursos dentro de uma VNet do Azure como se estivesse dentro dela. |

---

## 📍 4. Endereços IP de Saída (Outbound IPs)

Diferente do IP de entrada, os IPs de saída são usados quando o seu app faz uma chamada para fora.
* **Compartilhamento:** Os IPs de saída são compartilhados por todos os aplicativos que rodam na mesma família de máquinas virtuais na unidade de escala do Azure.
* **Mudança de IP:** O conjunto de IPs de saída pode mudar se você alterar o nível de preço (ex: mudar de Standard para PremiumV3).
* **Consulta via CLI:**
    ```bash
    # IPs ativos no momento
    az webapp show --resource-group <nome> --name <app> --query outboundIpAddresses --output tsv

    # Todos os IPs possíveis para a unidade de escala
    az webapp show --resource-group <nome> --name <app> --query possibleOutboundIpAddresses --output tsv
    ```

---

## ⚙️ 5. Comportamento Interno (Front-ends vs. Trabalhadores)
* **Front-ends:** Funções que recebem e roteiam as solicitações HTTP/HTTPS.
* **Trabalhadores (Workers):** Onde o código do seu aplicativo realmente roda. 
    * No plano **Standard+**, os trabalhadores são dedicados ao seu plano.
    * No plano **Free/Shared**, os trabalhadores são compartilhados entre vários clientes.