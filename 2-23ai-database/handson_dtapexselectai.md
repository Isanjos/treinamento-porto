# Oracle Autonomous AI Database Workshop

## 🎯 **Objetivos**

Neste workshop iremos explorar o Oracle Autonomous AI Database e algumas features que vêm em conjunto com seu provisionamento: **Oracle Data Transforms**, **Oracle APEX** e **Select AI**. O nosso objetivo é termos uma aplicação funcional rodando em APEX com Select AI configurado ao término do workshop.

### ⚠️ **ATENÇÃO**:

Durante este workshop, utilizaremos credenciais específicas. Mantenha-as seguras para uso nos próximos passos.
- **Usuário/Senha padrão**: `admin` / `WORKSHOPsec2019##`
- **Usuário DEMO**: `demo` / `WORKSHOPsec2019##`

**Aproveite sua experiência na Oracle Cloud!**


## 📌 Introdução

**O Oracle Autonomous AI Database oferece um banco de dados autônomo, seguro e de alto desempenho, integrado com ferramentas de transformação de dados, desenvolvimento low-code e funcionalidades de IA generativa.**

O Autonomous AI Database elimina a complexidade de gerenciamento de banco de dados através de automação completa, enquanto o Data Transforms facilita a ingestão e transformação de dados. O APEX permite criar aplicações web rapidamente, e o Select AI integra IA generativa diretamente ao banco de dados para consultas em linguagem natural.

**Recursos e Suporte**:
- **Documentação da Oracle Cloud**: [Oracle Autonomous Database Documentation](https://docs.oracle.com/en/cloud/paas/autonomous-database/index.html)
- **Oracle APEX**: [Application Express Documentation](https://docs.oracle.com/en/database/oracle/application-express/)
- **Select AI**: [Generative AI in Oracle Database](https://docs.oracle.com/en/cloud/paas/autonomous-database/select-ai.html)


<br>

## 1️⃣ Criação do Autonomous AI Database

Como primeira etapa de nosso workshop, faremos a criação de um Oracle Autonomous AI Database.


1. Clique no menu do canto superior esquerdo **☰** > **Oracle AI Database** > **Autonomous AI Database**
![Menu OCI](./imagens/Picture1.png)

2. Na sequência clique em **Create Autonomous Database**
![Create ADB](./imagens/Picture2.png)

3. Configure seu Autonomous Database:
  - **Display name**: `adb01`
  - **Workload type**: `Lakehouse`
  - **Administrator password**: `WORKSHOPsec2019##`

![Create ADB](./imagens/Picture3.png)
![Create ADB](./imagens/Picture4.png)
![Create ADB](./imagens/Picture5.png)

4. Mantenha as demais configurações padrão e clique em **Create Autonomous Database**

5. Aguarde até a conclusão da criação (status ficará verde)

## 2️⃣ Configuração Inicial do Banco de Dados
1. Após a criação, clique em **Database Actions** > **SQL**
![Create ADB](./imagens/Picture6.png)

2. Feche os wizards que aparecerão

3. Copie e cole o código abaixo e clique no botão **Execute Script**:

```sql

CREATE USER demo IDENTIFIED BY "WORKSHOPsec2019##";
GRANT dwrole TO demo;
GRANT unlimited tablespace TO demo;
GRANT READ, WRITE ON DIRECTORY data_pump_dir TO demo;
GRANT EXECUTE ON DBMS_CLOUD TO demo;
GRANT CREATE PROPERTY GRAPH TO demo;
GRANT EXECUTE ON DBMS_LOCK TO DEMO;
GRANT EXECUTE ON DBMS_CLOUD_AI TO DEMO;

BEGIN
    DBMS_NETWORK_ACL_ADMIN.APPEND_HOST_ACE(
        host => '*',
        ace => xs$ace_type(privilege_list => xs$name_list('connect'),
            principal_name => 'DEMO',
            principal_type => xs_acl.ptype_db));
END;
/

```

![Create ADB](./imagens/Picture7.png)

## 3️⃣ Acessar Data Transforms e Replicar Dados

Como próximo passo iremos carregar dados de um DB Oracle e transformá-lo utilizando uma ferramenta chamada Data Transforms.

### 3.1 Acesso ao Data Transforms
1. Volte à tela do seu Autonomous e clique em **Database Actions** > **View all database actions**
![Create ADB](./imagens/Picture8.png)

2. Clique na parte superior da tela que irá abrir em **Data Studio** > **Transformações de dados**
![Create ADB](./imagens/Picture9.png)

3. Faça o login na plataforma:
- **Usuário**: `admin`
- **Senha**: `WORKSHOPsec2019##`
![Create ADB](./imagens/Picture10.png)

### 3.2 Configuração de Conexões
1. Uma vez conectado no data transforms, clique em **Conexões** no canto esquerdo
2. Edite a conexão `adb01` (padrão que vem com a solução)
![Create ADB](./imagens/Picture11.png)

3. Corrija as credenciais e teste a conexão:
- **Usuário**: `admin`
- **Senha**: `WORKSHOPsec2019##`
![Create ADB](./imagens/Picture12.png)

4. Na tela de conexões, crie uma nova conexão do tipo **Oracle**
![Create ADB](./imagens/Picture13.png)

5. Utilize obrigatoriamente as informações a seguir:
- **Nome da conexão**: `orcl-origem`
- **String de conexão**: `jdbc:oracle:thin:@204.216.172.140:1521/swing`
- **Usuário**: `soe`
- **Senha**: `WORKSHOPsec2019##`
![Create ADB](./imagens/Picture14.png)


6. Clique em **Criar** e depois faça o teste de sua conexão
![Create ADB](./imagens/Picture15.png)
### 3.3 Importar Entidades de Dados
1. Clique em **Entidades de dados** no canto esquerdo > **Importar entidades de dados**

2. Selecione a conexão `orcl-origem` e o schema `SOE`
![Create ADB](./imagens/Picture16.png)

3. Clique em **Início** e no link que aparecerá para o job
4. Aguarde até a conclusão do job
![Create ADB](./imagens/Picture17.png)

5. Clique em **Home** (no canto superior esquerdo) > **Entidades de dados**
![Create ADB](./imagens/Picture18.png)

6. Note que teremos algumas tabelas e views mapeadas

### 3.4 Criar Projeto e Carga de Dados
1. No canto esquerdo clique em **Projetos** > **Criar projeto**
2. Dê o nome do seu projeto como `projeto01` e clique em **Criar**
![Create ADB](./imagens/Picture19.png)

3. No canto esquerdo clique em **Cargas de dados** e **Criar carga de dados**
![Create ADB](./imagens/Picture20.png)

4. Aceite as configurações iniciais da primeira tela
![Create ADB](./imagens/Picture21.png)

5. Na segunda tela escolha:
- **Banco de origem**: `orcl-origem`
- **Schema**: `soe`
![Create ADB](./imagens/Picture22.png)

6. Na terceira tela selecione:
- **Banco de destino**: `ADB01`
- **Schema**: `DEMO`
![Create ADB](./imagens/Picture23.png)

7. Na sequência clique no ícone marcado em rocho para selecionar todos os itens e clique no botão **Recriar** na parte superior
![Create ADB](./imagens/Picture25.png)

8. Clique em **Salvar e executar** (canto superior esquerdo - disquete e play)
![Create ADB](./imagens/Picture26.png)

9. Clique em `projeto01` na parte superior esquerda e volte para a aba de projetos
![Create ADB](./imagens/Picture27.png)

### 3.5 Criar Workflow com Transformação
1. Clique em **Workflow** > **Criar novo workflow** e dê o nome de `pipeline01`
![Create ADB](./imagens/Picture28.png)
![Create ADB](./imagens/Picture29.png)

2. No canto esquerdo, clique em **Cargas de Dados**, arraste e solte a etapa de carga de dados

3. Arraste e solte uma caixinha de **SQL** (na parte superior da tela)
![Create ADB](./imagens/Picture30.png)

4. Clique na caixinha SQL e na aba que aparecerá no canto direito, cole o código abaixo:
```sql

CREATE OR REPLACE VIEW DEMO.V_CUSTOMERDETAILS AS
SELECT
c.customer_id,
c.cust_first_name,
c.cust_last_name,
c.cust_email,
c.nls_language,
c.nls_territory,
c.credit_limit,
c.account_mgr_id,
c.customer_since,
c.customer_class,
c.suggestions,
c.dob,
c.mailshot,
c.partner_mailshot,
pa.address_id              AS preferred_address_id,
pa.house_no_or_name        AS preferred_house_no_or_name,
pa.street_name             AS preferred_street_name,
pa.town                    AS preferred_town,
pa.county                  AS preferred_county,
pa.country                 AS preferred_country,
pa.post_code               AS preferred_post_code,
pa.zip_code                AS preferred_zip_code,
pc.card_id                 AS preferred_card_id,
pc.card_type               AS preferred_card_type,
pc.card_number             AS preferred_card_number,
pc.expiry_date             AS preferred_card_expiry,
pc.is_valid                AS preferred_card_is_valid,
lo.last_logon_date,
lo.logon_count,
o.orders_count,
o.orders_total,
o.last_order_date,
o.last_order_id,
sysdate                    AS hub_created_at
FROM DEMO.customers c
LEFT JOIN DEMO.addresses pa
ON pa.address_id = c.preferred_address
LEFT JOIN DEMO.card_details pc
ON pc.card_id = c.preferred_card
LEFT JOIN (
SELECT customer_id,
MAX(logon_date) AS last_logon_date,
COUNT(*) AS logon_count
FROM DEMO.logon
GROUP BY customer_id
) lo
ON lo.customer_id = c.customer_id
LEFT JOIN (
SELECT
customer_id,
COUNT(*) AS orders_count,
NVL(SUM(order_total),0) AS orders_total,
MAX(order_date) AS last_order_date,
MAX(order_id) KEEP (DENSE_RANK LAST ORDER BY order_date, order_id) AS last_order_id
FROM DEMO.orders
GROUP BY customer_id
) o
ON o.customer_id = c.customer_id;

```

5. Clique em **Salvar** (disquete) e execute o pipeline (clicando no ícone de play)

6. Acompanhe e veja se teve sucesso em sua execução
![Create ADB](./imagens/Picture31.png)

## 4️⃣ Criação APEX + Select AI
Na última parte de nosso workshop iremos explorar o Oracle APEX e Select AI.
### 4.1 Acesso ao APEX
1. Volte à tela do OCI e clique no ícone do canto superior esquerdo **☰** > **Oracle AI Database** > **Autonomous AI Database**
![Create ADB](./imagens/Picture32.png)

2. Encontre seu autonomous, clique no nome do mesmo

3. Na sequência em **Tool configuration**, copie a **URL APEX (Public Access URL)** e cole no navegador
![Create ADB](./imagens/Picture33.png)

4. Faça o login na plataforma com a senha: `WORKSHOPsec2019##`
![Create ADB](./imagens/Picture34.png)

### 4.2 Criação do Workspace
1. Escolha **Schema existente** na hora da criação do workspace
2. Preencha as informações conforme abaixo:
- **Workspace Name**: `DEMO_WS`
- **Database User**: `DEMO`
- **Workspace Password**: `WORKSHOPsec2019##`

![Create ADB](./imagens/Picture35.png)
![Create ADB](./imagens/Picture36.png)

3. Concluída a criação do workspace, faça o logoff (no canto superior direito)
![Create ADB](./imagens/Picture37.png)

4. Na tela de login, utilize as credenciais:
- **Workspace**: `DEMO_WS`
- **Username**: `demo`
- **Password**: `WORKSHOPsec2019##`
![Create ADB](./imagens/Picture38.png)

### 4.3 Configuração de Chave API OCI
1. Volte no OCI, clique no avatar do canto superior direito da tela e **User Settings**
![Create ADB](./imagens/Picture39.png)

2. Clique em **Tokens and Keys** e **Add API Key**
![Create ADB](./imagens/Picture40.png)

3. Na tela que irá se abrir:
- Clique em **Download Private Key**
- Clique em **Download Public Key**
- Clique em **Create Key**
![Create ADB](./imagens/Picture41.png)

4. Guarde as chaves baixadas e o fingerprint gerado

### 4.4 Configuração de Comentários da View
1. De volta no APEX, clique em **SQL Workshop** > **SQL Scripts** > **Create**
![Create ADB](./imagens/Picture42.png)
![Create ADB](./imagens/Picture43.png)


2. Dê um nome ao seu script
3. Cole os comandos abaixo e clique em **Run**:
![Create ADB](./imagens/Picture44.png)

```sql

COMMENT ON COLUMN V_CUSTOMERDETAILS.CUSTOMER_ID IS 'Identificador único do cliente.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.CUST_FIRST_NAME IS 'Primeiro nome do cliente.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.CUST_LAST_NAME IS 'Sobrenome do cliente.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.CUST_EMAIL IS 'E-mail principal cadastrado pelo cliente.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.NLS_LANGUAGE IS 'Idioma preferencial do cliente.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.NLS_TERRITORY IS 'Território/região preferencial do cliente.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.CREDIT_LIMIT IS 'Limite de crédito atribuído ao cliente.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.ACCOUNT_MGR_ID IS 'Identificador do gerente de conta do cliente.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.CUSTOMER_SINCE IS 'Data em que o cliente iniciou relacionamento com a empresa.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.CUSTOMER_CLASS IS 'Classificação do cliente (ex.: padrão, premium, VIP).';
COMMENT ON COLUMN V_CUSTOMERDETAILS.SUGGESTIONS IS 'Preferências, notas ou sugestões registradas para o cliente.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.DOB IS 'Data de nascimento do cliente.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.MAILSHOT IS 'Indica se o cliente aceita receber e-mails promocionais.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.PARTNER_MAILSHOT IS 'Indica se o cliente aceita receber e-mails de parceiros.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.PREFERRED_ADDRESS_ID IS 'ID do endereço preferido do cliente.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.PREFERRED_HOUSE_NO_OR_NAME IS 'Número ou nome da residência no endereço preferido.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.PREFERRED_STREET_NAME IS 'Nome da rua do endereço preferido.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.PREFERRED_TOWN IS 'Cidade do endereço preferido.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.PREFERRED_COUNTY IS 'Condado/região do endereço preferido.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.PREFERRED_COUNTRY IS 'País do endereço preferido.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.PREFERRED_POST_CODE IS 'Código postal do endereço preferido.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.PREFERRED_ZIP_CODE IS 'CEP/ZIP do endereço preferido.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.PREFERRED_CARD_ID IS 'Identificador do cartão preferido do cliente.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.PREFERRED_CARD_TYPE IS 'Tipo de cartão preferido (ex.: Visa, MasterCard).';
COMMENT ON COLUMN V_CUSTOMERDETAILS.PREFERRED_CARD_NUMBER IS 'Número do cartão preferido (mascarado ou protegido).';
COMMENT ON COLUMN V_CUSTOMERDETAILS.PREFERRED_CARD_EXPIRY IS 'Data de expiração do cartão preferido.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.PREFERRED_CARD_IS_VALID IS 'Indica se o cartão preferido é válido.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.LAST_LOGON_DATE IS 'Data do último logon do cliente.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.LOGON_COUNT IS 'Quantidade total de logons do cliente.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.ORDERS_COUNT IS 'Quantidade total de pedidos realizados pelo cliente.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.ORDERS_TOTAL IS 'Valor total gasto pelo cliente em pedidos.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.LAST_ORDER_DATE IS 'Data do último pedido do cliente.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.LAST_ORDER_ID IS 'ID do pedido mais recente realizado pelo cliente.';
COMMENT ON COLUMN V_CUSTOMERDETAILS.HUB_CREATED_AT IS 'Data/hora da criação do registro na view.';
```

4. Valide o output
![Create ADB](./imagens/Picture45.png)

### 4.5 Configuração do Select AI
1. Clique em **SQL Workshop** > **SQL Commands** na parte superior do APEX
![Create ADB](./imagens/Picture46.png)

2. Copie e cole o comando abaixo substituindo os valores de credenciais pelas informações da sua chave OCI:
![Create ADB](./imagens/Picture47.png)

```sql

BEGIN
    DBMS_CLOUD.CREATE_CREDENTIAL (
        credential_name => 'API_CRED',
        user_ocid       => 'ocid1.user.oc1...',  -- Substitua pelo seu User OCID
        tenancy_ocid    => 'ocid1.tenancy.oc1...',  -- Substitua pelo seu Tenancy OCID
        private_key     => '<CHAVE.PEM>',  -- Cole aqui o conteúdo da sua chave privada
        fingerprint     => '<FINGERPRINT>');  -- Cole aqui o fingerprint
END;
/

BEGIN
    DBMS_CLOUD_AI.CREATE_PROFILE(
        profile_name => 'OCI_GENAI',
        attributes   => '{"provider": "oci",
            "model":"meta.llama-3.3-70b-instruct" ,
             "credential_name": "API_CRED",
             "object_list": [{"owner": "DEMO","name": "V_CUSTOMERDETAILS"}],
             "region": "sa-saopaulo-1",
             "comments":"true"
   }');
END;
/

```

3. Selecione todo o conteúdo e clique em **Run**

### 4.6 Importação da Aplicação APEX
1. Clique em **App Builder** > **Import** na parte superior
![Create ADB](./imagens/Picture48.png)

2. Faça o download da aplicação apex navegando na URL abaixo e clique no botão de download:

[https://github.com/caiogusto2/oracleapex/blob/main/SelectAI/selectai.sql](https://github.com/caiogusto2/oracleapex/blob/main/SelectAI/selectai.sql)
![Create ADB](./imagens/Picture49.png)

3. De volta no APEX, escolha o arquivo recém baixado e siga apertando os botões verdes até finalizar a importação
![Create ADB](./imagens/Picture50.png)
![Create ADB](./imagens/Picture51.png)
![Create ADB](./imagens/Picture52.png)
![Create ADB](./imagens/Picture53.png)

4. Por último clique em **Run Application**
![Create ADB](./imagens/Picture54.png)

5. Coloque as credenciais:
- **Usuário**: `demo`
- **Senha**: `WORKSHOPsec2019##`
![Create ADB](./imagens/Picture55.png)

6. Na aba que irá abrir selecione `OCI_GENAI` e clique em **Fechar**
![Create ADB](./imagens/Picture56.png)

## 5️⃣ Teste da Aplicação
### 5.1 Consulta com Select AI
1. Teste sua aplicação perguntando: **"qual o somatório de aniversários mês a mês"**
![Create ADB](./imagens/Picture57.png)

### 5.2 Criação de Gráfico
1. Clique no botão **Explore** > **Actions** > **Chart**
![Create ADB](./imagens/Picture58.png)
2. Selecione o gráfico de barras
![Create ADB](./imagens/Picture59.png)
3. Aloque as dimensões:
- **Label**: Mês
- **Value**: Quantidade_de_aniversarios
![Create ADB](./imagens/Picture60.png)
![Create ADB](./imagens/Picture61.png)

### 5.3 Explicação de Consulta
1. Clicar em **Explore** no canto superior esquerdo da tela
2. Na sequência clique em **Explain**
![Create ADB](./imagens/Picture62.png)
3. Clique em **Explain** na parte superior para retornar a tela inicial

### 5.4 Teste com Generative AI
1. Agora desmarque **"ask your database"**
2. Pergunte qualquer coisa para a GenAI, por exemplo: **"quais as capitais dos estados do Brasil"**
![Create ADB](./imagens/Picture63.png) 

<br>

## 🎉🎉 **Parabéns! Você concluiu o Workshop!** 🎉🎉
Você agora possui uma aplicação funcional rodando em APEX com Select AI configurado, demonstrando a integração completa entre Autonomous Database, Data Transforms, APEX e Generative AI.

<br>

## 👥 Agradecimentos
- **Autores** - Time de Especialistas Oracle
- **Autor Contribuinte** - Caio Oliveira, Isabelle Anjos
- **Última Atualização Por/Data** - Dezembro 2025

## 🛡️ Declaração de Porto Seguro (Safe Harbor)
O texto a seguir tem como objetivo traçar a orientação dos nossos produtos em geral. É destinado somente a fins informativos e não pode ser incorporado a um contrato. Ele não representa um compromisso de entrega de qualquer tipo de material, código ou funcionalidade e não deve ser considerado em decisões de compra. O desenvolvimento, a liberação, a data de disponibilidade e a precificação de quaisquer funcionalidades ou recursos descritos para produtos da Oracle estão sujeitos a mudanças e são de critério exclusivo da Oracle Corporation.

Esta é a tradução de uma apresentação em inglês preparada para a sede da Oracle nos Estados Unidos. A tradução é realizada como cortesia e não está isenta de erros. Os recursos e funcionalidades podem não estar disponíveis em todos os países e idiomas. Caso tenha dúvidas, entre em contato com o representante de vendas da Oracle.