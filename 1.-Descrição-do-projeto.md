## 📄 Vídeo de apresentação
link : 

## 📄 Tema do sistema

O grande desafio das PMEs hoje não é apenas atrair clientes, mas mantê-los engajados em meio a tanto ruído digital. Visando resolver a baixa conversão e o distanciamento no pós-venda, este projeto apresenta um CRM focado em comunicação direta. Através da integração de envios de mensagens com o WhatsApp, a plataforma permite a criação de campanhas, disparo mensagens segmentadas de promoções e ofertas de nicho, garantindo que a mensagem certa chegue ao cliente onde ele mais está presente.

E tema é relevante para mim pois trabalhei em uma empresa onde foi adotado uma ferramenta parecida, e pude ver na prática o quanto ela pode ajudar empresas PME em semanas de baixo giro de caixa a aumentar seu fluxo de vendas.

## Descrição do sistema

Este CRM permitirá algumas funcionalidades para a criação dessas campanhas que será divulgada, como também um dashboard que permetirá que o usuário consiga a acompanhar o andar da sua operção, o sistema permite:
* Criar Campanhas;
* Registrar Usuários;
* Configurar um disparo da campanha;
* Configurar um público segmentado para o envio do disparo;
* Acompanhar os resultados coletados do envio na dashboard da campanha.

## Impacto Esperado

Com a criação deste projeto, espera-se que seus usuários consigam alavancar suas vendas em períodos mais amenos do mês ao segmentar o público-alvo através de perfis de lead, além de uma gestão mais eficiente quando divulgarem seus produtos utlizando algum canal de comunicação como o WhatsApp, com isto reduzindo seus esforços operacionais, com toda a jornada da criação da campanha ao acompanhamento de resultados ficando centralizada em um único lugar, eliminando o uso de planilhas e ferramentas desconectadas.

## Requisitos Funcionais e Não Funcionais

### Requisitos Funcionais

* O sistema deve permitir que o usuário realize login com e-mail e senha, mantendo a sessão ativa por meio de cookies, e bloqueando o acesso às páginas protegidas para usuários não autenticados;
* O sistema deve restringir o acesso às funcionalidades de acordo com o cargo do usuário autenticado (ex: manager_marketing), redirecionando para login caso o perfil não tenha permissão;
* O sistema deve permitir criar, visualizar, editar e excluir campanhas, contendo título, subtítulo, descrição, datas de início e término, imagem de capa e status;
* O sistema deve permitir criar perfis de lead e associar múltiplos perfis a uma campanha, possibilitando segmentação do público-alvo;
* O sistema deve permitir o upload de uma imagem de capa por campanha, aceitando apenas arquivos nos formatos JPEG, PNG ou WEBP com tamanho máximo de 2MB;
* O sistema deve paginar a listagem de campanhas, exibindo um número limitado de registros por página.

### Requisitos Não Funcionais

* Sistema deve guardar a senha dos usuários criptografando em hash utlizando o encrypted;
* Sistema deve bloquear o limite de requisições evitando um ataque ddos;
* Sistema deve salvar os usuários no banco utlizando uuid para impedir ataques aos usuários com id sequencial;
* Sistema deve impedir sql injection;
* O sistema deve validar o tipo real dos arquivos enviados por upload através da leitura dos magic bytes do arquivo (via finfo), não confiando apenas na extensão ou no tipo MIME informado pelo browser.

## Tecnologias e Infraestrutura

O projeto foi desenhado para ser escalável e de fácil implantação, utilizando as seguintes tecnologias:

###
**PHP**  
**PostgreSQL**  
**Tailwind**  
**Docker & Docker Compose**

## Uso de Inteligência Artificial

Claude (Anthropic) assistente de IA conversacional utilizado ao longo de todo o desenvolvimento do projeto como apoio técnico, revisão de código e documentação.

### Geração e revisão de código
Auxiliou na escrita de classes PHP seguindo o padrão do framework MVC do projeto, como o CampaignImage (service de upload), o LeadProfilesController e as validações customizadas em Validations.php. Em cada caso, o código gerado foi adaptado ao padrão já existente no projeto e não apenas copiado.

### Debugging de erro de permissão:

"mkdir(): Permission denied — File: /var/www/app/Services/CampaignImage.php"

Resultado: identificação de que o diretório uploads pertencia ao usuário local e não ao www-data, resolvido com sudo chown -R www-data:www-data public/assets/uploads.

