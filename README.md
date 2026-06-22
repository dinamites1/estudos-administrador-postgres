# estudos-administrador-postgres
Aqui esta todos os meus registros que fiz enquanto estudo sobre Administração de Banco de Dados Postgresql.
Tudo que esta aqui foi escrito com base em pesquisas que fiz em diversas fontes (Documentação oficial do postgresql, Artigos Alura, 4linux...)


# Administração postgres

# **Começar**

##  	Conectar e conectar direto em um banco:

		$ sudo \-u postgres psql  
$ sudo \-u postgres psql nome\_banco  
	

### 	Conectar em um servidor diferente:

			psql \-h endereco\_do\_servidor \-p porta \-U usuario \-d nome\_do\_banco

## Listar todos bancos de dados:

		postgres=\# \\l

## Conectar a um banco de dados:

		postgres=\# \\c nome\_banco

Desconectar:  
		postgres=\# \\q

# **Trabalhando**

	Mostrar versão:  
		SHOW SERVER\_VERSION;

Mostrar arquivo de configuração (postgresql.conf)  
	 show config\_file

Mostrar status do sistema:  
\\conninfo

Mostrar ambiente de variável:  
	 SHOW ALL;

Mostrar permissões do usuário atual:  
	\\du  
	  
	Mostrar todas as tabelas de um database:  
		\\dt

	Listar funções:  
		\\df \<schema\> 

# **Cluster**

Criar um cluster:

[https://www.postgresql.org/docs/current/creating-cluster.html](https://www.postgresql.org/docs/current/creating-cluster.html)

Iniciando um cluster:

[https://www.postgresql.org/docs/current/server-start.html](https://www.postgresql.org/docs/current/server-start.html)

# **Administração do Banco de dados**

## Tunning Postgres

Configurações do postgres (tunning):  
[https://www.postgresql.org/docs/current/config-setting.html](https://www.postgresql.org/docs/current/config-setting.html)  
Nesse vídeo podemos ter uma noção de como fazer as configurações:  
[https://cursos.alura.com.br/course/postgresql-administracao-otimizacao/task/80479](https://cursos.alura.com.br/course/postgresql-administracao-otimizacao/task/80479),

### Logs, como configurar e visualizar:

tudo é explicado ai no link do vídeo☝️

### postgresql.conf:

**Função:** Controla as configurações gerais do servidor PostgreSQL.

**Utilidade:** Aqui você configura parâmetros como portas de escuta (port), diretórios de logs, quantidade de memória usada pelo PostgreSQL, número máximo de conexões, ajuste de desempenho, e muito mais. Basicamente, ele contém configurações que afetam o comportamento geral do servidor.

#### **Configurações mais comuns e importantes:**

### 	

1. ##### `shared_buffers`: 

   Determina quanto de RAM o Postgresql pode usar como cache 

2. ##### `work_mem:` 

   Esse parâmetro controla a quantidade de memória usada em operações como ordenação e hash de tabela, sendo importante para a performance das resoluções SQL

3. ##### `maintenance_work_mem:` 

   O valor dele é o limite de memória para operações de manutenção (VACUUM e REINDEX)

    

4. ##### `effective_cache_size`: 

   É a estimativa da quantidade de memória que o sistema operacional disponibiliza para armazenar dados em cache de disco.

      

5. ##### `max_connections:` 

   Limita o número de conexões abertas simultaneamente. Quanto mais conexões, mais pesado o servidor fica 


### PG\_HBA.CONF:

Os arquivos pg\_hba.conf e postgresql.conf são dois arquivos de configuração essenciais no PostgreSQL. Eles controlam, respectivamente, o acesso ao banco de dados e várias configurações do servidor.

**Função:** Controla as permissões de acesso ao banco de dados, determinando quais usuários podem se conectar e de onde (IPs), além de especificar o método de autenticação utilizado.

**Utilidade:** Ele define as regras de autenticação do PostgreSQL, como "host", "local", "peer", "md5", entre outros. Por exemplo, você pode permitir que um usuário se conecte a uma máquina remota usando uma senha ou apenas permitir conexões locais com autenticação por sistema operacional.

**Principais regras de autenticação e o que cada uma delas faz:**

##### 1\. `trust`

* **O que faz**: Permite que qualquer cliente se conecte sem fornecer uma senha, confiando que o cliente é autêntico.  
* **Uso comum**: Ambientes de desenvolvimento ou situações onde a segurança de conexão não é uma preocupação, como um servidor local seguro.  
* **Cuidado**: Muito insegura, pois não há verificação de credenciais.

  ##### 2\. `password`

* **O que faz**: O cliente precisa fornecer uma senha em texto simples, mas o PostgreSQL não faz hash dessa senha.  
* **Uso comum**: Pouco comum, pois a senha é transmitida em texto claro. Geralmente evitada em favor de métodos mais seguros.  
* **Cuidado**: A senha é enviada em texto claro pela rede, então use apenas em redes confiáveis ou sobre canais seguros (como SSL).

  ##### 3\. `md5`

* **O que faz**: Solicita ao cliente que forneça uma senha e a senha é transmitida usando o hash MD5, o que a torna mais segura do que o método `password`.  
* **Uso comum**: Método padrão para autenticação de senha em PostgreSQL. A senha não é transmitida em texto claro.  
* **Cuidado**: MD5 é considerado relativamente seguro, mas não tão forte quanto métodos mais modernos.

  ##### 4\. `scram-sha-256`

* **O que faz**: Usa o protocolo `SCRAM-SHA-256` para autenticação, que é um método de hash de senha mais forte e moderno que o MD5.  
* **Uso comum**: Em sistemas onde a segurança é uma preocupação maior, `scram-sha-256` é preferível ao `md5` por ser mais robusto contra ataques de força bruta.  
* **Cuidado**: Requer PostgreSQL 10 ou superior. Recomendado para quem busca mais segurança na autenticação por senha.

  ##### 5\. `peer`

* **O que faz**: Funciona apenas em conexões locais (unix socket). Verifica a identidade do usuário do sistema operacional para autenticar automaticamente no PostgreSQL, sem senha.  
* **Uso comum**: Comum em sistemas UNIX/Linux para conexões locais, onde o usuário do sistema e o usuário do banco de dados devem ser o mesmo.  
* **Cuidado**: Só deve ser usado quando há confiança na segurança local do servidor.

  ##### 6\. `ident`

* **O que faz**: Usa um servidor externo ou serviço local de `ident` para verificar o nome do usuário do sistema operacional que está tentando se conectar, comparando com o nome de usuário no PostgreSQL.  
* **Uso comum**: Mais comum em redes locais confiáveis, onde o `ident` é usado para mapear os usuários do sistema operacional para os usuários do banco de dados.  
* **Cuidado**: Depende de um serviço `ident` que pode não ser confiável ou seguro. Melhor evitar em ambientes inseguros ou expostos à internet.

  ##### 7\. `ldap`

* **O que faz**: Autentica o usuário usando um servidor LDAP (Lightweight Directory Access Protocol). O cliente fornece um nome de usuário e senha, que são verificados no servidor LDAP.  
* **Uso comum**: Em empresas ou grandes redes onde há um servidor LDAP centralizado para autenticação.  
* **Cuidado**: Requer uma configuração de servidor LDAP funcional e configurada adequadamente.

  ##### 8\. `radius`

* **O que faz**: Autentica usando um servidor RADIUS (Remote Authentication Dial-In User Service). O PostgreSQL envia o nome de usuário e a senha ao servidor RADIUS para verificação.  
* **Uso comum**: Em redes corporativas onde a autenticação centralizada é necessária via servidor RADIUS.  
* **Cuidado**: Requer um servidor RADIUS externo para autenticação.

  ##### 9\. `cert`

* **O que faz**: Exige que o cliente forneça um certificado SSL, que é verificado pelo PostgreSQL. O nome comum (CN) do certificado deve corresponder ao nome de usuário do banco de dados.  
* **Uso comum**: Quando se deseja autenticação por certificado para conexões seguras e criptografadas.  
* **Cuidado**: Requer configuração de certificados SSL, mas é muito seguro.

  ##### 10\. `gss`

* **O que faz**: Usa o protocolo GSSAPI (Generic Security Services Application Program Interface) para autenticação, comum em ambientes com Kerberos.  
* **Uso comum**: Em redes corporativas que utilizam Kerberos para autenticação centralizada.  
* **Cuidado**: Requer configuração e infraestrutura de Kerberos, o que pode ser complexo.

  ##### 11\. `sspi`

* **O que faz**: Similar ao `gss`, mas específico para autenticação no Windows usando SSPI (Security Support Provider Interface).  
* **Uso comum**: Em ambientes Windows onde se utiliza autenticação integrada do Active Directory.  
* **Cuidado**: Específico para plataformas Windows.

  ##### 12\. `pam`

* **O que faz**: Usa o sistema PAM (Pluggable Authentication Modules) do sistema operacional para autenticar usuários.  
* **Uso comum**: Quando se quer integrar a autenticação do PostgreSQL com os métodos de autenticação do sistema operacional.  
* **Cuidado**: Requer que o PAM esteja configurado corretamente no sistema.

# **Stack Builder: Componentes Adicionais**

	O Stack Builder é uma aplicação que permite instalar componentes adicionais do PostgreSQL \- como drivers de conexão, ferramentas de administração, bibliotecas de programação, entre outros. O Stack Builder é importante porque:

1. Facilita a instalação: Permite que o usuário instale novos componentes com poucos cliques, sem a necessidade de buscas manuais.  
2. Mantém a compatibilidade: Os componentes disponíveis foram testados para garantir compatibilidade com a versão do PostgreSQL instalada.  
3. Ampla gama de ferramentas: Oferece uma coleção abrangente de ferramentas que podem aprimorar o desempenho, a segurança e a funcionalidade do PostgreSQL.

Para podermos ver todas as extensões que tem no postgres podemos utilizar o seguinte comando:  
	select \* from pg\_avaible\_extensions

São muitos componentes, porém os mais importantes de um DBA saber são esses:

## Categoria: Add-ons, tools and utilities

**EDB Language Pack**

* Descrição: Este pacote inclui traduções e localizações para diferentes idiomas que podem ser aplicadas ao PostgreSQL.  
* Funcionalidade: Permite que o PostgreSQL suporte mensagens de erro, logs e outras interfaces em diversos idiomas, facilitando o uso para usuários que não falem inglês.

**pgAgent (64 bit) for PostgreSQL 16**

* Descrição: pgAgent é uma ferramenta de agendamento de tarefas para PostgreSQL.  
* Funcionalidade: Permite a execução automatizada de tarefas agendadas, como backups, manutenção de banco de dados e execução de scripts SQL.

**pgBouncer**

* Descrição: pgBouncer é um pool de conexões para PostgreSQL.  
* Funcionalidade: Ele atua como um intermediário entre clientes e o servidor PostgreSQL, gerenciando e reutilizando conexões para reduzir a sobrecarga de conexão e melhorar a performance. É especialmente útil em ambientes de alta carga onde a criação de novas conexões é custosa.

## Categoria: Database Drivers:

**Npgsql v3.2.6-3**

* Descrição: Npgsql é um driver de .NET para PostgreSQL.  
* Funcionalidade: Permite que aplicações escritas em linguagens compatíveis com .NET (como C\# e VB.NET) se conectem e interajam com bancos de dados PostgreSQL. Ele é essencial para desenvolvedores que estão construindo aplicações .NET que necessitam de persistência de dados no PostgreSQL.

**pgJDBC v42.2.7-1**

* Descrição: pgJDBC é um driver JDBC para PostgreSQL.  
* Funcionalidade: Permite que aplicações Java se conectem a bancos de dados PostgreSQL. JDBC (Java Database Connectivity) é um padrão de API que Java usa para interagir com bases de dados relacionais, tornando este driver crucial para desenvolvedores Java que precisam acessar dados armazenados no PostgreSQL.

**psqlODBC (32 bit) v13.02.0000-1**

Descrição: psqlODBC é um driver ODBC (Open Database Connectivity) para PostgreSQL, disponível em versões de 32 bits e 64 bits.  
Funcionalidade: O ODBC é um padrão que permite que aplicações possam se conectar a bases de dados de uma maneira independente do sistema e do banco de dados específico. Este driver permite que aplicações que suportam ODBC se conectem ao PostgreSQL. A versão de 32 bits é necessária para aplicações que ainda são executadas em ambientes de 32 bits.

**psqlODBC (64 bit) v13.02.0000-1**

* Descrição: Esta é a versão de 64 bits do driver psqlODBC para PostgreSQL.  
* Funcionalidade: Funciona da mesma forma que a versão de 32 bits, mas é otimizada para ambientes de 64 bits, que são mais comuns em sistemas modernos. Este driver é ideal para aplicações que operam em sistemas operacionais de 64 bits e precisam de acesso ao PostgreSQL.

## Categoria: EnterpriseDB Tools

Observação: A EnterpriseDB (EDB) é uma empresa especializada em fornecer soluções empresariais baseadas no sistema de gerenciamento de banco de dados PostgreSQL. Ela é reconhecida como um dos principais contribuidores para o desenvolvimento e a promoção do PostgreSQL no mercado empresarial.

**Migration Toolkit v55.7.0-1**

* Descrição: O Migration Toolkit é uma ferramenta que auxilia na migração de bancos de dados de outros sistemas de gerenciamento de banco de dados (DBMS) para PostgreSQL.  
* Funcionalidade: Suporta migrações de DBMS como Oracle, MySQL, e outros para PostgreSQL, facilitando a conversão de esquemas, dados e até mesmo procedimentos armazenados e funções.

**PEM SQL Profiler Plugin for PostgreSQL 16 (64 bit) v4.1**

* Descrição: Este plugin é parte do Postgres Enterprise Manager (PEM) e oferece funcionalidades de perfilamento SQL.  
* Funcionalidade: Permite monitorar e analisar a performance de consultas SQL executadas no PostgreSQL, identificando gargalos e possibilitando a otimização de desempenho.

**Postgres Enterprise Manager Agent v8.7.1-2 / v9.6.0-1**

* Descrição: Agentes do Postgres Enterprise Manager (PEM) que são instalados nos servidores PostgreSQL.  
* Funcionalidade: Esses agentes coletam dados de performance, métricas de uso e outras informações do servidor PostgreSQL, enviando-os para o servidor PEM para análise e monitoramento centralizado.

**Postgres Enterprise Manager Server v8.7.1-2 / v9.6.0-1**

* Descrição: O servidor do Postgres Enterprise Manager (PEM) centraliza o gerenciamento e monitoramento de múltiplos servidores PostgreSQL.  
* Funcionalidade: Proporciona uma interface gráfica e um conjunto de ferramentas para monitorar, gerenciar e otimizar servidores PostgreSQL distribuídos, incluindo alertas, relatórios e dashboards.

**Replication Server v6.2.19-1 / v7.7.0-1**

* Descrição: O Replication Server é uma ferramenta que facilita a replicação de dados entre servidores PostgreSQL.  
* Funcionalidade: Suporta replicação unidirecional e bidirecional, permitindo a sincronização de dados entre múltiplas instâncias de PostgreSQL para redundância, balanceamento de carga e disponibilidade.

**SQL/Protect for PostgreSQL 16 (64 bit) v16.0-2**

* Descrição: SQL/Protect é uma ferramenta de segurança que adiciona uma camada de proteção contra SQL Injection e outras vulnerabilidades em aplicações que utilizam PostgreSQL.  
* Funcionalidade: Monitora e analisa consultas SQL em tempo real, detectando e bloqueando padrões suspeitos que possam indicar ataques de injeção SQL ou outras tentativas de exploração maliciosa.

## Categoria: Spatial Extensions

**PostGIS** é uma extensão para o PostgreSQL que permite o armazenamento, consulta e manipulação de dados geoespaciais.

* Adiciona suporte para tipos de dados geométricos e geográficos, permitindo o armazenamento de pontos, linhas, polígonos e outras formas geométricas.  
* Inclui uma ampla gama de funções para realizar operações espaciais, como cálculos de área e distância.  
* Suporte para índices R-Tree que melhora significativamente o desempenho das consultas espaciais.  
* PostGIS é compatível com os padrões OGC (Open Geospatial Consortium), garantindo que as operações e formatos de dados sejam consistentes com outras ferramentas e serviços geoespaciais.

## Categoria: Web Development

* PEM-HTTPD: Este módulo refere-se ao servidor HTTP Apache configurado para ser utilizado com o Postgres Enterprise Manager (PEM). Então, se você instalar o PEM, deve ter um destes servidores Apache configurados na sua máquina para que eles sejam publicados neste servidor de aplicação web.

# **Limpeza do Banco de Dados:**

Quando damos um update, ou delete, o postgres não apaga ou atualiza de fato o registro do disco, então para podermos fazer isso e liberar mais espaço utilizamos o VACUUM. (Regularmente o postgres faz isso sozinho).

para saber quantas tuplas mortas possui o banco de dados:

**SELECT relname, n\_dead\_tup FROM pg\_stat\_user\_tables;**

Para saber quanto de memória o banco de dados esta usando:

**SELECT pg\_size\_pretty(pg\_relation\_size('instrutor'));**

### Vacuum

1. O VACUUM apenas limpa as “tuplas mortas”.  
2. O VACUUM FULL também compacta os registros para poupar ainda mais espaço.   
3. O VACUUM ANALYSE além de limpar as “tuplas mortas”, também analisa as tabelas para atualizar as estatísticas do planejador de queries.  
4. O VACUUM VERBOSE além de limpar as tuplas mortas,  exibe um relatório detalhado das operações realizadas durante o processo de limpeza e otimização da tabela.  
 


### Reindex

Quando temos muita modificação sendo feita numa tabela ou na base de dados como um todo, é interessante reindexar. É um processo relativamente demorado, mas que atualiza a tabela de índices do PostgreSQL. Ou seja, basicamente ele está dizendo “dá uma limpada no que temos de informação, não só nas estatísticas, mas como está armazenado a relação entre uma chave primária e sua linha".

### 

### Analyze

O Analyze atualiza as estatísticas usadas pelo otimizador de consultas para decidir a melhor estratégia de execução de consultas. É interessante utilizá-lo após inserir, atualizar ou excluir muitos registros em uma tabela, para garantir que o otimizador tenha informações atualizadas sobre a distribuição dos dados.

# **Índices**

## 	**O que são?:**

Os Índices são fundamentais para otimizar o desempenho das consultas SQL, pois quando executamos comandos como SELECT em tabelas grandes, o processo pode ser extremamente lento se não possuírem índices.  
Sem índices, o banco de dados examina cada linha da tabela para encontrar os dados solicitados, resultando em um desempenho baixo e demorando muito para apresentar a resposta. Portanto o índice é uma estrutura separada da tabela que melhora a velocidade das operações de recuperação de dados.  
\*É possível comparar o índice a um índice de livro, que nos permite localizar rapidamente uma página ao procurar por um assunto específico.

## **Tipos de índice:**

Existem diversos tipos de índices do Postgres:

### Índice B-Tree: 

	O  índice B-tree (árvore binária), é o mais utilizado e emprega um algoritmo de árvore para localizar elementos na tabela de forma mais rápida. Ele é ideal para consultas que envolvem teste de intervalo, como maior, menor, menor ou igual. Embora funcione bem para buscas  de igualdade, existe um tipo de índice específico mais adequado para esse tipo de consulta.  
**CREATE** INDEX idx\_codigo\_do\_produto\_btree **ON** tabela\_de\_produtos (CODIGO\_DO\_PRODUTO);

#### Aprofundando no B-Tree:

	O índice B-Tree é uma estrutura de árvore balanceada onde os dados são organizados em níveis. O nível da árvore refere-se à altura da arvore, e cada nível contém os nós:

##### 

##### O que são nós?:

Os **nós** são os componentes principais da estrutura da árvore. Eles armazenam as **chaves do índice** e os **ponteiros** para outros nós ou registros da tabela. Cada **nó** na B-Tree pode ser uma **página de índice**, pois os dados do índice são armazenados dentro dessas páginas.  
Exemplo visual:  
![][image1]

**Nó raiz:** É o primeiro nó da árvore, podendo ter 2 tipos de filhos, nós internos ou nós folhas, e se o índice for pequeno, o nó raiz pode ser diretamente  um nó folha.

**Nós internos:** São os nós intermediários entre o nó raiz e os nós folhas. Ele contém  **chaves** (valores indexados) e **ponteiros** para outros nós, servindo como “mapa” para encontrar os dados mais rapidamente

**Nós folhas:** São os **nós finais**, ou seja, **não possuem filhos**. Contêm as **chaves do índice** e os **ponteiros para os registros reais da tabela**. Quando o PostgreSQL precisa buscar um registro, ele percorre os nós internos até alcançar um nó folha e seguir seu ponteiro para encontrar os dados na tabela.

##### O que são Folhas?:

No contexto de índice B-Tree, as páginas armazenamos nós dos índices, que podem ser:

* **Página raiz** (contém o nó raiz).  
* **Páginas internas** (contêm nós internos).  
* **Páginas folha** (contêm nós folha com ponteiros para os registros reais).

Uma página é a unidade básica de armazenamento no PostgreSQL. Cada página tem **8 KB** de tamanho  
	Exemplo visual:  
![][image2]

### Índice Hash:

	O índice Hash utiliza tabelas Hash na memória para organizar os dados da tabela, tornando- se mais eficiente para consultas que envolvem igualdades. Embora o índice B-tree também possa lidar com esse tipo de consulta, o índice Hash é mais eficaz para esse próposito  
**CREATE** INDEX idx\_cpf\_cliente\_hash **ON** tabela\_de\_clientes **USING** HASH (CPF); 

### Índice GIST:

Esse índice é utilizado para ordenar dados geográficos. Ele também possui uma extensão **SP-GIST** que utiliza uma variante de posicionamento de mapas:  
**CREATE** INDEX idx\_tabela\_de\_clientes\_geo **ON** tabela\_de\_clientes\_geo **USING** GIST (geometria);

### Outros: 

	Outro índice interessante é o índice BRIN, que é mais compacto  e pode ser utilizado em tabelas muito grandes para consultas com intervalos de valores

\*Cada índice tem suas vantagens e desvantagens, e é importante que a pessoa DBA conheça e saiba quando utilizar o índice correto, dependendo da natureza das consultas e do campo a ser indexado 

## **Índices Especiais**

	

### Índices Parciais:

	Um índice parcial é aplicado apenas a um subconjunto de linhas da tabela, baseado em uma condição (uma cláusula WHERE). Isso reduz o tamanho do índice e melhora a eficiência em casos específicos.  
**CREATE** INDEX idx\_bairro\_parcial **ON** tabela\_de\_clientes (BAIRRO) **WHERE** BAIRRO \= 'Centro'; 

* #### Observações do índice parcial:

Um **índice parcial** só cobre as linhas que atendem a uma condição específica, o que significa que **menos linhas são indexadas**, resultando em um índice menor. Atualizações no índice só ocorrem quando a condição do índice é atendida o que resulta em um **tamanho menor do índice** (ocupa menos espaço no disco), assim como  
uma **redução no custo de escrita** pois como o índice parcial tem menos entradas, operações como `INSERT` ou `UPDATE` afetam menos linhas.  
Esse tipo de índice deve ser usado em casos de uso com condições específicas onde apenas um subconjunto de linhas é frequentemente consultado, como produtos "ativos" ou pedidos "pendentes". Também podendo ser uma escolha em casos onde o índice normal estiver tornando as operações de escrita muito lentas (e a consulta atende os critérios de trazer apenas um subconjunto de linhas)

\*É importante estar atento pois o índice parcial só será aproveitado se a condição dele for atendida, caso não for, o benefício do índice será perdido

### Índice Funcional:

O índice funcional (ou baseado em expressão) é criado com base no resultado de uma função ou expressão aplicada a uma ou mais colunas. Ele é útil para consultas que realizam transformações constantes nas colunas.  
Esse índice será usado quando houver uma condição (exemplo: where nome like ‘victor’) envolvendo a função (LOWER(NOME)), como:  
**CREATE** INDEX idx\_nome\_lower **ON** tabela\_de\_vendedores (LOWER(NOME));  
 

* #### Observações do índice funcional

	Um **índice funcional** é baseado no resultado de uma função ou expressão aplicada às colunas. Como ele exige calcular o valor da função para atualizar o índice, pode ter um impacto maior em operações de escrita do que um índice normal.  
Esse impacto maior acontece porque durante uma operação de escrita, o banco precisa:

1. Avaliar a função ou expressão para o novo valor.  
2. Atualizar o índice com o resultado calculado.

Porém esse impacto pode ser menor se:

1. Se a tabela tem um volume de escrita **baixo**.  
2. Se o índice funcional é aplicado a consultas muito frequentes, o ganho em **leitura** pode compensar o custo adicional em **escritas**.

### Índice Composto:

	Um índice composto é criado para abranger **duas ou mais colunas** da tabela. Ele é ideal quando consultas frequentemente filtram ou ordenam os dados com base em múltiplas colunas.  
**CREATE** INDEX idx\_bairro\_idade **ON** tabela\_de\_clientes (IDADE, BAIRRO);

* #### Observações do índice composto:

	Um **índice composto** cobre duas ou mais colunas e pode impactar as operações de escrita de forma semelhante a um índice normal, mas com alguns agravantes. Como o índice composto abrange 2 ou mais colunas, **se uma das colunas forem alteradas, o índice inteiro precisa ser atualizado.**

Porém esse impacto pode ser menor se:

1. Se ambas as colunas são raramente alteradas (por exemplo, se são campos estáveis, como `categoria` ou um código único).  
2. O índice composto otimiza muitas consultas frequentes envolvendo ambas as colunas, compensando o impacto nas escritas.

# **Monitoramento**

## **pg\_stat\_activity e pg\_stat\_statements**

### 	pg\_stat\_activity:

#### 	O que é?:

**`pg_stat_activity`** é uma visão (view) do PostgreSQL que fornece informações em tempo real sobre todas as conexões e atividades no banco de dados. É muito útil para monitorar sessões ativas, comandos sendo executados, tempo de execução de queries, usuários conectados e muito mais.  
	

#### 	O que contém?:

A visão retorna uma linha para cada conexão ao banco, com colunas que fornecem detalhes como:

* **`datid` e `datname`**: ID e nome do banco de dados.  
* **`pid`**: ID do processo do backend.  
* **`usename`**: Nome do usuário conectado.  
* **`client_addr` e `client_port`**: Endereço e porta do cliente conectado.  
* **`state`**: Estado atual da conexão (ex.: `active`, `idle`, `idle in transaction`, etc.).  
* **`query`**: A query SQL que está sendo executada ou que foi a última executada.  
* **`query_start`**: Hora de início da execução da query.  
* **`backend_start`**: Hora de início do backend para essa conexão.

#### 	Como usar?:

Você pode consultar o `pg_stat_activity` diretamente para monitorar a atividade no banco. Aqui estão exemplos:

1. Listar todas as conexões ativas:

SELECT \* FROM pg\_stat\_activity;

2.  Ver queries que estão executando há mais de 1 minuto:

SELECT pid, usename, query, state, now() \- query\_start AS runtime  
FROM pg\_stat\_activity  
WHERE state \= 'active' AND now() \- query\_start \> interval '1 minute';

3. Finalizar uma query específica (usando o PID):

SELECT pg\_terminate\_backend(\<pid\>);

#### Links:

[https://cursos.alura.com.br/course/postgresql-administracao-monitoramento/task/167784](https://cursos.alura.com.br/course/postgresql-administracao-monitoramento/task/167784)

### pg\_statements:

	

#### 	O que é?:

**`pg_stat_statements`** é uma extensão do PostgreSQL que coleta estatísticas de execução de todas as queries executadas no banco. Ao contrário do `pg_stat_activity`, ele agrega dados por query, permitindo uma análise histórica e mais detalhada de desempenho.

#### 	O que contém?:

Depois de habilitar a extensão, ela cria uma visão com informações como:

* **`queryid`**: Identificador único da query.  
* **`query`**: O texto da query (sem valores reais nos parâmetros).  
* **`calls`**: Número de vezes que a query foi executada.  
* **`total_time`**: Tempo total de execução dessa query.  
* **`min_time`, `max_time` e `mean_time`**: Tempo mínimo, máximo e médio de execução.  
* **`rows`**: Total de linhas retornadas.  
* **`shared_blks_hit`, `shared_blks_read`**: Métricas sobre o uso de cache e I/O.

	

#### 	Como usar?:

1. ##### Habilitação:

   A extensão **pg\_stat\_statements** deve ser habilitada adicionando ‘pg\_stat\_statements’ao [shared\_preload\_libraries](https://www.postgresql.org/docs/current/runtime-config-client.html#GUC-SHARED-PRELOAD-LIBRARIES) em postgresql.conf, pois requer memória compartilhada adicional. Isso significa que é necessário reiniciar o servidor para adicionar ou remover o módulo.

   Ao acessar o arquivo postgresql.com procuramos por algumas configurações e adicionamos a extensão da seguinte forma:  
   shared\_preload\_libraries \= 'pg\_stat\_statements'  
   pg\_stat\_statements.track \= all  
      
   E por fim, reiniciamos o servidor:  
   sudo systemctl restart postgresql

2. ##### Criação:

   Depois devemos criar a extensão no banco de dados para utiliza-la:  
   CREATE EXTENSION pg\_stat\_statements;  
 


3. ##### Utilização:

Após habilitar, podemos consultar a visão **`pg_stat_statements`** para monitorar algumas informações, por exemplo:

1. Listar as queries mais demoradas:

   SELECT query, total\_time, calls, mean\_time

   FROM pg\_stat\_statements

   ORDER BY total\_time DESC

   LIMIT 10;

2. Identificar queries executadas com mais frequência:

   SELECT query, calls, total\_time

   FROM pg\_stat\_statements

   ORDER BY calls DESC

   LIMIT 10;


3. Limpar os dados acumulados (resetar estatísticas):  
   SELECT pg\_stat\_statements\_reset();

### Comparação e Documentação:

[![][image3]](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW)  
[https://www.postgresql.org/docs/current/monitoring-stats.html\#MONITORING-PG-STAT-ACTIVITY-VIEW](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW)

## Monitoramento de Índices

### 	O que é?:

O Monitoramento do índice serve para verificar como está a saúde do índice, em outras palavras verificamos como está eficiência com que eles são usados nas consultas e se ainda estão otimizados para os padrões de acesso aos dados. Índices mal gerenciados podem aumentar o tempo de busca em vez de reduzi-lo.  
	Para fazermos esse monitoramento utilizamos extensões e funções para verificar estatísticas e acompanhar informações como tamanho do índice, taxa de uso, fragmentação, entre outros.

### Ferramentas e extensões

#### pg\_stat\_user\_indexes/pg\_stat\_all\_indexes:

Essas visões mostram estatísticas de uso dos índices, ajudando a entender a eficiência e a frequência com que os índices estão sendo acessados (ou que nunca foram utilizados)

1. **relid**: O OID (Object Identifier) da tabela à qual o índice pertence.  
2. **indexrelid**: O OID do próprio índice.  
3. **schemaname**: O nome do esquema onde a tabela e o índice estão localizados.  
4. **relname**: O nome da tabela à qual o índice pertence.  
5. **indexrelname**: O nome do índice.  
6. **idx\_scan**: Quantidade de vezes que esse índice foi usado para buscar dados.  
7. **idx\_tup\_read**: Número de registros lidos pelo índice (isto é, registros que foram encontrados na busca pelo índice).  
8. **idx\_tup\_fetch**: Número de linhas efetivamente retornadas para a consulta

**select** \* **from** pg\_stat\_all\_indexes  
**select** \* **from** pg\_stat\_user\_indexes

#### pg\_statio\_all\_indexes:

Essa view ajuda a monitorar a eficiência do uso de cache e acessos aos blocos de dados, fornecendo informações sobre a quantidade de leituras realizadas nos índices, ajudando a entender o quanto os índices dependem do cache em memória (`shared buffers`) ou se estão sendo carregados frequentemente do disco (o que pode indicar um problema de desempenho).

1. **relid**: O OID (Object Identifier) da tabela à qual o índice pertence.  
2. **indexrelid**: O OID do índice.  
3. **schemaname**: Nome do esquema onde o índice está localizado.  
4. **relname**: Nome da tabela à qual o índice pertence.  
5. **indexrelname**: Nome do índice.  
6. **idx\_blks\_read**: Número de blocos de índice **lidos do disco**.  
7. **idx\_blks\_hit**: Número de blocos de índice **encontrados no cache (shared buffers)**.

### Funções

	A função da extensão pgstattuple, **pgstatindex(),** fornece informações sobre para podermos analisar a estrutura e a fragmentação de um índice.

#### 	o que faz:

Ele retorna estatísticas de um índice, como o quanto de espaço útil está sendo usado, porcentagem de preenchimento, e o espaço desperdiçado (Fragmentação)  
	  
Para ativar essa função:  
CREATE EXTENSION pgstattuple;

E para executar a análise em um índice específico:  
SELECT \* FROM pgstatindex('nome\_do\_indice');

1. **`version`** → Versão da arvore b-tree.  
2. **`tree_level`** → Nível da árvore B-tree, indicando quantos niveis de nós exitem entre a raiz e as páginas folha (as paginas folhas sempre serão o nivel 0).  
3. **`index_size`** → Tamanho total do índice em bytes.  
4. **`root_block_no`** → Número do bloco raiz da árvore B-tree, esse bloco raiz é o ponto de partida para as buscas no índice. Se esse número mudar constantemente, pode ser sinal de fragmentação  
5. **`internal_pages`** → Quantidade de páginas internas do índice.  
6. **`leaf_pages`** → Quantidade de páginas folha (onde os ponteiros para os registros reais estão armazenados).  
7. **`empty_pages`** → Quantidade de páginas vazias. O espaço dentro da página **não é reutilizado imediatamente**, então a página fica vazia, mas ainda existe fisicamente no índice, então mesmo que a página não tenha dados uteis, ainda sim o Postgresql precissa percorrelas, desperdiçando tempo e espaço.  
8. **`deleted_pages`** → Páginas que foram marcadas como excluídas. O Postgresql não percorre ela, mas ainda sim ela ocupa espaço  
9. **`avg_leaf_density`** → Mostra o quanto do espaço nelas está sendo realmente usado.  
10. **`leaf_fragmentation`** → Indica fragmentação nas páginas folha. A fragmentação acontece quando a ordem lógica das páginas folha não corresponde à ordem física delas no arquivo do índice. Isso pode ocorrer após muitas inserções e deleções.  
    

## Explain

### O que é?:

Esse comando exibe o plano de execução que o planejador do PostgreSQL gera para a instrução fornecida, com isso podemos ver qual é a ordem que o postgres segue para fazer as queries. Ao entendermos esses planos de execução, podemos escolher o plano certo que corresponde à estrutura da consulta e às propriedades dos dados, e assim conseguimos manter um bom desempenho.

### Como funciona?:

O explain mostra como as tabelas envolvidas em uma instrução serão escaneadas por varredura de índice ou varredura sequencial, etc, e se múltiplas tabelas forem usadas, que tipo de algoritmo de junção será usado. Vale lembrar que utilizando apenas o Explain é retornado apenas o plano de execução **estimado** sem executar a query

*As informações mais importantes e úteis que o explain retorna são o custo inicial antes que a primeira linha possa ser retornada e o custo total para retornar o conjunto de resultados completo.*

### Sintaxe básica do explain:

EXPLAIN \[ ( option \[, ...\] ) \] select \* from tabela;

onde option pode ser um dos seguintes:

![][image4]

1. **ANALYZE**: O Analyze executa o “select \* from tabela” e retorna as estatísticas e tempo de execução **reais** nas informações, incluindo o tempo total decorrido gasto em cada nó do plano e o número de linhas retornadas.  
   1. EXPLAIN ANALYZE SELECT \* FROM tabela;

2. **VERBOSE**: O Verbose fornece informações adicionais sobre o plano de execução da query, tornando a saída mais detalhada que o EXPLAIN padrão. Algumas das informações adicionais são:  
   1. Lista de colunas de saída para cada nó do plano de execução;  
   2. Detalhes de esquema para tabelas e funções envolvidas;  
   3. Expressões completas em vez de formas abreviadas;  
   4. Tipos de dados das colunas envolvidas;  
   5. Aliases usados na query.

E sua sintaxe é:  
	      a.   EXPLAIN (VERBOSE) SELECT \* FROM tabela WHERE condicao;

3. **COSTS**: O Costs exibe os custos estimados pelo otimizador para cada operação no plano de execução. Esses custos são valores abstratos que indicam o custo relativo de cada etapa do plano, considerando fatores como leitura de disco, CPU e número de linhas. Ele mostra também o número estimado de linhas e a largura média (em bytes) das linhas processadas. Por padrão, essa opção é ativada.  
    **Sintaxe:**  
      EXPLAIN (COSTS) SELECT \* FROM tabela WHERE condicao;

     
4. **SETTINGS**: O Settings informa quais configurações do PostgreSQL afetaram a geração do plano de execução. Isso pode incluir parâmetros como `enable_seqscan`, `work_mem`, `effective_cache_size` e outros que influenciam diretamente na escolha do plano. É útil para auditoria e análise de comportamento do otimizador.  
    **Sintaxe:**  
      EXPLAIN (SETTINGS) SELECT \* FROM tabela;

5. **GENERIC\_PLAN**: O Generic Plan força o uso de um plano genérico ao invés de um plano customizado por parâmetro (como em *prepared statements*). Isso permite analisar como o PostgreSQL executaria a consulta sem considerar valores específicos de entrada, útil para entender como funcionam os planos genéricos em execução repetida.  
    **Sintaxe:**  
      EXPLAIN (GENERIC\_PLAN TRUE) EXECUTE nome\_do\_prepared\_statement;

     
6. **BUFFERS**: O Buffers mostra estatísticas detalhadas sobre a atividade de I/O de buffers (páginas de disco ou memória) durante a execução da query. Indica quantos blocos foram lidos do disco, quantos estavam em cache e quantos foram escritos. Só tem efeito quando usado junto com `ANALYZE`.  
    **Sintaxe:**  
      EXPLAIN (ANALYZE, BUFFERS) SELECT \* FROM tabela;

     
7. **SERIALIZE**: O Serialize permite visualizar como o plano de execução seria serializado em diferentes formatos — `NONE` (sem serialização), `TEXT` (representação em texto), ou `BINARY` (formato binário). Essa opção é mais usada em contextos de debugging ou análise interna de como os planos são armazenados/transmitidos.  
    **Sintaxe:**  
      EXPLAIN (SERIALIZE TEXT) SELECT \* FROM tabela;

     
8. **WAL**: O WAL (Write-Ahead Logging) exibe informações sobre a quantidade de dados gerados para o WAL durante a execução da query. Isso é útil principalmente para comandos de escrita como `INSERT`, `UPDATE` e `DELETE`, ajudando a entender o impacto da query na geração de logs para recuperação.  
    **Sintaxe:**  
      EXPLAIN (ANALYZE, WAL) INSERT INTO tabela VALUES (...);

     
9. **TIMING**: O Timing controla a exibição dos tempos reais gastos em cada nó do plano. Ele é ativado automaticamente com `ANALYZE`, mas pode ser desativado com `TIMING FALSE`, o que reduz a sobrecarga da análise de desempenho. Útil quando se quer avaliar apenas contagens e buffers, sem medir tempo.  
    **Sintaxe:**  
      EXPLAIN (ANALYZE, TIMING FALSE) SELECT \* FROM tabela;

     
10. **SUMMARY**: O Summary adiciona ao final do `EXPLAIN ANALYZE` um resumo com estatísticas agregadas, como tempo total, número total de linhas, buffers totais e dados de WAL, se habilitados. Está ativado por padrão com `ANALYZE`, mas pode ser desativado com `SUMMARY FALSE`.  
     **Sintaxe:**  
       EXPLAIN (ANALYZE, SUMMARY FALSE) SELECT \* FROM tabela;

      
11. **MEMORY**: O Memory mostra estatísticas sobre o uso de memória durante a execução da query. Informa quanto de memória foi usado por cada nó do plano, inclusive em estruturas temporárias como *hash tables* e *sorts*. Só tem efeito com `ANALYZE`.  
     **Sintaxe:**  
       EXPLAIN (ANALYZE, MEMORY) SELECT \* FROM tabela;

      
12. **FORMAT**:  
     O Format define o formato de saída do plano de execução. As opções são:

    1. TEXT: formato padrão e mais legível para humanos;  
    2. JSON: útil para análise programática;  
    3. YAML e XML: opções mais estruturadas para integração com ferramentas. Permite adaptar a saída de acordo com a necessidade (leitura humana ou automação).  
        **Sintaxe:**  
          EXPLAIN (FORMAT JSON) SELECT \* FROM tabela;

### Documentação explain

[https://www.postgresql.org/docs/current/using-explain.html](https://www.postgresql.org/docs/current/using-explain.html)  
[https://www.postgresql.org/docs/current/sql-explain.html](https://www.postgresql.org/docs/current/sql-explain.html)

## **I/O: Identificando as consultas que mais geram**

### 	

### O que é?: 

**I/O (Input/Output)** refere-se às operações de entrada e saída, que envolvem a troca de dados entre a memória principal e o disco ou outros dispositivos de armazenamento. Em um banco de dados como o PostgreSQL, operações de I/O podem ocorrer, por exemplo, quando os dados são lidos do disco para serem carregados na memória ou quando as alterações são gravadas de volta no disco.

Consultas que envolvem muitas operações de I/O tendem a ser mais lentas, pois acessar dados no disco é mais demorado do que acessar dados na memória.

**I/O (Input/Output)**, ou **entrada e saída**, acontece quando o computador **lê** ou **escreve** dados em algum lugar, como o disco rígido ou a memória.

No contexto de bancos de dados como o PostgreSQL:

1. **Entrada (Input):** O banco **lê os dados** do disco para usá-los. Por exemplo, quando você faz uma consulta que precisa acessar informações armazenadas no disco.  
2. **Saída (Output):** O banco **escreve** dados no disco. Isso acontece quando você insere ou atualiza informações.

## **Análise de Carga:**

Quando falamos em monitorar carga, referimo-nos às **conexões enviadas para o servidor**. Trata-se das cargas que o servidor está recebendo de requisição de processamento e como ele está se comportando com essas conexões. Monitorar essa carga é importante para entender o comportamento do PostgreSQL.  
Quando requisitamos algo para o PostgreSQL, esse processamento envolve uma série de parâmetros que determinam se será ou não performático. Um deles é o **consumo de CPU¹.**  
Também é essencial verificar o uso de **memória das conexões.** Se houver falta de RAM para uma conexão, isso pode levar ao uso de swap em disco (Swap: uma técnica do sistema operacional para gerenciar memória virtual usando parte do armazenamento, disco ou SSD, como uma extensão temporária da memória RAM quando ela esta cheia), resultando em lentidão para a conexão apresentar uma resposta.

### **Como funciona o consumo de CPU no PostgreSQL¹**

1. **Execução de Consultas**:  
   * Quando uma consulta é enviada ao PostgreSQL, o servidor realiza várias operações, como análise sintática (parsing), planejamento, otimização e execução.  
   * Essas etapas exigem ciclos de CPU, especialmente para consultas complexas que envolvem muitas operações de junção, agregação ou cálculos.  
2. **Processamento em Paralelo**:  
   * O PostgreSQL suporta paralelismo para determinadas operações, como varredura de tabelas, junções e agregações. Nesse caso, múltiplos processos podem usar a CPU ao mesmo tempo para acelerar a execução.  
   * Cada processo paralelo usa um núcleo da CPU, dependendo da configuração do sistema e da quantidade de núcleos disponíveis.  
3. **Gerenciamento de Buffers**:  
   * O PostgreSQL utiliza memória (Shared Buffers) para reduzir operações de E/S em disco, mas o gerenciamento dessa memória também consome CPU, especialmente em sistemas com alta taxa de concorrência.  
4. **Background Workers**:  
   * Processos como o autovacuum, checkpoints e replicação lógica ou física consomem CPU em segundo plano, garantindo a manutenção do banco de dados.  
5. **Operações Administrativas**:  
   * Tarefas como criação de índices, análise de estatísticas e manutenção de tabelas também exigem uso significativo de CPU.

\*Cada processamento possui um PID (Process ID) interno do sistema operacional, permitindo verificar o consumo de CPU. Uma conexão que consome muita CPU pode indicar consultas pesadas e falta de recursos no servidor.

### 

### **Verificando conexões ativas:**

Um jeito de verificar as conexões ativas é utilizando o **pg\_stat\_activity** como já visto anteriormente.

### **Estatísticas de desempenho Banco**

	  
Para ver as estatísticas dos clusters dos bancos de dados que estão abertos podemos utilizar o pg\_stat\_databse:

SELECT  
    datname,  
    numbackends,  
    xact\_commit,  
    xact\_rollback,  
    blks\_read,  
    blks\_hit,  
    tup\_returned,  
    tup\_fetched,  
    tup\_inserted,  
    tup\_updated,  
    tup\_deleted  
FROM  
    pg\_stat\_database;

## **Pooling:**

Pooling em um banco de dados PostgreSQL refere-se à prática de reutilizar conexões ao banco de dados, em vez de abrir e fechar uma nova conexão para cada solicitação. Essa técnica melhora a eficiência e o desempenho, especialmente em aplicativos que realizam muitas consultas curtas e frequentes.

Um pool de conexões mantém um número pré-determinado de conexões abertas e as reutiliza quando necessário. Isso reduz a sobrecarga de tempo e recursos que seria exigida para estabelecer novas conexões repetidamente.

**Vantagens do pooling de conexões:**

* **Desempenho**: Evita a sobrecarga de criação/destruição de conexões.  
* **Eficiência**: Gerencia melhor o uso de recursos do servidor.  
* **Escalabilidade**: Facilita o suporte a um maior número de conexões simultâneas.

Ferramentas populares para implementar pooling no PostgreSQL incluem o **PgBouncer** e o **Pgpool-II**.

### PgBouncer:

O **PgBouncer** é um servidor de pooling de conexões leve para o PostgreSQL. Ele atua como um intermediário entre os clientes que acessam o banco de dados e o próprio PostgreSQL, gerenciando e reutilizando conexões. Isso ajuda a otimizar o desempenho de sistemas que realizam muitas conexões curtas e frequentes ao banco.

#### Como o PgBouncer funciona:

* **Pooling de Conexões**: Em vez de criar e fechar conexões toda vez que um cliente se conecta ao PostgreSQL, o PgBouncer mantém um conjunto de conexões ativas no banco de dados e as distribui conforme necessário.  
* **Redução de Sobrecarga**: Criar e destruir conexões consome recursos. Ao reutilizar conexões, o PgBouncer reduz a carga no PostgreSQL e melhora o tempo de resposta.  
* **Múltiplos Modos de Pooling**:  
  * **Session pooling**: A conexão do cliente é atribuída a uma única conexão de banco de dados durante a sessão inteira.  
  * **Transaction pooling**: A conexão do cliente é atribuída a uma conexão de banco apenas durante uma transação.  
  * **Statement pooling**: Cada comando SQL individual recebe uma conexão separada.

#### Benefícios:

* **Escalabilidade**: Permite que um banco de dados PostgreSQL suporte mais conexões simultâneas.  
* **Desempenho**: Melhora o tempo de resposta, especialmente para aplicações com muitas requisições rápidas.  
* **Uso eficiente de recursos**: Minimiza o consumo de memória e CPU gerado pela gestão de muitas conexões.

O PgBouncer é amplamente usado para grandes sistemas onde o número de conexões simultâneas pode ser alto, mas o banco de dados pode não ser capaz de gerenciar todas de forma eficiente por conta própria.

#### Configurando o PgBouncer:

[https://cursos.alura.com.br/course/postgresql-administracao-monitoramento/task/168549](https://cursos.alura.com.br/course/postgresql-administracao-monitoramento/task/168549)

### PGBENCH:

O pgbench é uma ferramenta para testes de desempenho. Ele é projetado para simular um ambiente de carga com várias transações e medir o desempenho do banco de dados. O pgbench executa consultas e transações com cargas de trabalho personalizadas, permitindo que você teste a capacidade de processamento do PostgreSQL sob diferentes níveis de estresse.   
Aqui estão algumas funcionalidades principais:

* **Simulação de transações**: O pgbench pode executar transações padrão ou personalizadas com comandos SQL.  
* **Testes de desempenho**: Ele mede o tempo que o servidor PostgreSQL leva para processar um número especificado de transações.  
* **Escalabilidade**: É possível testar com diferentes números de conexões simultâneas e threads.  
* **Parâmetros ajustáveis**: O usuário pode configurar a quantidade de clientes, o número de transações, o tempo de execução e o nível de paralelismo.

#### Como Utilizar?:

##### 1\. Instalar o pgbench

Se você já tem o PostgreSQL instalado, o pgbench pode ter vindo junto. Caso contrário, instale o pacote de ferramentas do PostgreSQL:

sudo apt-get install postgresql-contrib

##### 2\. Criar uma base de dados de testes

O pgbench precisa de um banco de dados no PostgreSQL para realizar os testes. Crie um banco de dados, caso ainda não tenha um:

createdb nome\_do\_banco

##### 3\. Inicializar os dados de teste

Antes de começar a rodar o pgbench, você precisa popular o banco de dados com dados de benchmark. Para isso, use o seguinte comando:

pgbench \-i nome\_do\_banco

Aqui, a flag \-i inicializa o banco com dados de teste. Por padrão, ele cria três tabelas (pgbench\_accounts, pgbench\_branches, pgbench\_history) com um número predefinido de registros.

Você também pode definir o tamanho do banco de dados com a opção \-s (escala). Por exemplo, para criar um banco com 10 vezes mais registros:

pgbench \-i \-s 10 nome\_do\_banco

##### 4\. Executar o benchmark

Agora que o banco de dados está preparado, execute o benchmark com o comando:

pgbench nome\_do\_banco

Isso iniciará o pgbench com as configurações padrão, simulando 10 clientes conectados simultaneamente, cada um executando transações até atingir 10 segundos de execução.

##### 5\. Ajustar parâmetros de execução

Você pode personalizar as opções de execução com os seguintes parâmetros:

**Número de clientes (conexões simultâneas)**: Define quantas conexões de cliente você quer simular. Exemplo com 20 clientes:

pgbench \-c 20 nome\_do\_banco

**Número de threads**: Para definir quantas threads de execução serão usadas. Exemplo com 4 threads:

pgbench \-j 4 nome\_do\_banco

* Threads são linhas de execução que permitem que diferentes partes de um programa rodem ao mesmo tempo, maximizando o uso do processador, especialmente em CPUs com múltiplos núcleos. Nesse contexto, as threads distribuem a carga de trabalho pelos núcleos da CPU, simulando múltiplos clientes conectados ao banco de dados. Isso torna os testes mais realistas e eficientes em servidores multicore.

Em resumo:

* **Processo**: Instância independente de um programa, com seu próprio espaço de memória.  
* **Thread**: Unidade de execução dentro de um processo, compartilhando o espaço de memória.

Ao rodar o *pgbench* com múltiplas threads em uma máquina multicore, cada thread pode ser executada em um núcleo diferente, otimizando o desempenho. Isso oferece:

* Melhor desempenho ao distribuir o trabalho.  
* Paralelismo para execução simultânea de tarefas.  
* Aproveitamento máximo de CPUs multi-core.)

**Duração do teste**: Defina por quanto tempo, em segundos, o teste será executado. Exemplo com 60 segundos:

pgbench \-T 60 nome\_do\_banco

**Número de transações**: Define quantas transações cada cliente deve executar. Exemplo com 100 transações por cliente:

pgbench \-t 100 nome\_do\_banco

##### 6\. Visualizar resultados

Depois de executar o comando, o pgbench apresentará os resultados, incluindo métricas como:

* **TPS (Transactions per Second)**: Taxa de transações por segundo.  
* **Latência**: Tempo médio por transação.

Esses dados ajudam a avaliar o desempenho do seu banco de dados PostgreSQL sob carga.

##### Exemplo completo de uso

Aqui está um exemplo de uso com 30 clientes, 5 threads e 120 segundos de execução:

pgbench \-c 30 \-j 5 \-T 120 nome\_do\_banco

Isso simula 30 clientes simultâneos em 5 threads, rodando transações por 120 segundos.

Se quiser um teste mais avançado, também é possível criar scripts SQL personalizados para o pgbench usar nas transações.

# Backups:

## Backup Lógico:

O backup lógico refere-se ao processo de exportar os dados e a estrutura do banco de dados em um formato que pode ser facilmente manipulado, migrado ou restaurado. No PostgreSQL, isso é feito com a ferramenta pg\_dump, que gera um arquivo .sql contendo comandos SQL ou um arquivo .custom que pode ser restaurado posteriormente usando psql ou pg\_restore.

### Pg\_dump:

O pg\_dump é um utilitário para fazer backup de um banco de dados PostgreSQL. Ele realiza backups consistentes mesmo se o banco de dados estiver sendo usado simultaneamente. O pg\_dump não bloqueia o acesso de outros usuários ao banco de dados (leitores ou escritores). Os dumps podem ser gerados em formato de script (.sql) ou arquivo compactado. 

Formatos de Backup:  
![][image5]

1. ##### Backup .sql:

	O **.sql** é um formato de backup simples e legível por humanos, no qual os dados e a estrutura do banco são exportados como comandos SQL. Esse arquivo contém instruções de criação de tabelas (`CREATE TABLE`), inserção de dados (`INSERT INTO`) e até mesmo a criação de índices e constraints, dependendo de como o comando `pg_dump` é executado. Esse formato é ideal para migração de dados entre diferentes versões de banco de dados ou entre servidores diferentes, pois é fácil de editar ou inspecionar. As vantagens do .sql é que ele pode ser editado manualmente e é compatível com muitas funções do banco de dados, em contrapartida a restauração pode ser mais lenta em comparação a outros formatos, especialmente em banco de dados grandes. Para restaurar a partir desse script, podemos inseri-lo no [psql](https://www.postgresql.org/docs/current/app-psql.html) como iremos ver daqui a pouco.

###### *Criação do backup:*

A sintaxe básica para criamos o dump .sql é a seguinte:

pg\_dump \-U usuario \-d nome\_do\_banco \-F p \-f backup.sql

Explicação dos parâmetros:

* \-U usuario: Define o usuário do PostgreSQL que realizará o backup.  
* \-d nome\_do\_banco: Nome do banco de dados que será exportado.  
* \-F p: Define o formato do backup. O formato "p” deve der usado para se quiser um arquivo .sql legível.  
* \-f backup.sql: Nome do arquivo de saída contendo o backup.

Caso o PostgreSQL esteja rodando em outra máquina ou porta diferente, você pode especificar:

pg\_dump \-h host \-p porta \-U usuario \-d nome\_do\_banco \-F c \-f backup.sql

###### *Restauração .sql:*

utilize o psql:

psql \-U usuario \-d nome\_do\_banco \-f backup.sql

2. ##### Backup .dump:

	O **.dump** (ou às vezes .backup) é o formato gerado pelo comando `pg_dump` quando a opção `-Fc` (formato customizado) é usada. Ele cria um arquivo binário comprimido, que não é legível por humanos, mas é otimizado para armazenamento e restauração eficientes. Esse formato inclui todas as informações do banco de dados, como tabelas, índices, funções, e outros objetos do banco, e pode ser restaurado de maneira mais rápida do que o arquivo `.sql`. As vantagens de usar esse formato é pela compactação automática, o que economiza espaço de armazenamento além de ter uma restauração mais rápida do que  formato .sql e suporte para backups incrementais e restaurações específicas de objetos, como tabelas ou esquemas. No entanto, algumas desvantagens desse formato é a menor flexibilidade para migração entre versões do banco de dados, além de esse formato não ser legível por humanos, descartando a possibilidade de inspeção e edição dos dados

###### *Criação do backup:*

Para criar um backup no formato .dump, utilize o comando:  
pg\_dump \-U usuario \-d nome\_do\_banco \-F c \-f backup.dump

Explicação dos parâmetros:

* \-U usuario → Define o usuário do PostgreSQL que realizará o backup.  
* \-d nome\_do\_banco → Nome do banco de dados que será exportado.  
* \-F c → Define o formato **custom** (arquivo binário específico do PostgreSQL).  
* \-f backup.dump → Nome do arquivo de backup gerado.

Se o PostgreSQL estiver rodando em outro servidor ou porta, adicione:

pg\_dump \-h host \-p porta \-U usuario \-d nome\_do\_banco \-F c \-f backup.dump

###### *Restaurando o .dump:*

pg\_restore \-U usuario \-d nome\_do\_banco backup.dump

Se o banco de dados ainda **não existir**, primeiro crie-o e depois restaure:

createdb \-U usuario nome\_do\_banco  
pg\_restore \-U usuario \-d nome\_do\_banco backup.dump

###### *Restaurando Esquemas ou Tabelas Específicas:*

Como o formato \-F c permite restauração parcial, você pode restaurar apenas tabelas ou esquemas específicos:

pg\_restore \-U usuario \-d nome\_do\_banco \-t nome\_da\_tabela backup.dump

Ou restaurar em paralelo para mais velocidade:

pg\_restore \-U usuario \-d nome\_do\_banco \-j 4 backup.dump

*(O \-j 4 significa que ele usará 4 threads para a restauração, tornando-a mais rápida.)*

3. ##### Backup Directory:

	Esse formato é uma maneira eficiente e organizada de fazer dumps de bancos de dados, especialmente quando se lida com bancos grandes ou precisa de restaurações rápidas. Ao usar esse formato, em vez de gerar um único arquivo (como acontece com os formatos .sql, .dump ou .tar), o PostgreSQL cria uma pasta contendo vários arquivos separados. Esses arquivos incluem os dados das tabelas, metadados e outros elementos do banco, distribuídos em partes para melhor gerenciamento. A principal vantagem desse formato é a capacidade de usar paralelismo durante a restauração, o que acelera significativamente o processo em bancos volumosos. Além disso, os arquivos dentro do diretório são compactados automaticamente, economizando espaço em disco sem precisar de compressão manual.

###### *Criação do backup:*

pg\_dump \-U usuario \-F d \-f caminho/do/diretorio nome\_do\_banco

Explicação dos parâmetros:

* \-U usuario → Define o usuário do PostgreSQL que realizará o backup.  
* \-F d → Define o formato **directory** (cria um diretório com todos os dados).  
* \-f backup.dump → Nome do diretório que será o dump. Atenção, esse diretório **não deve existir previamente** — o `pg_dump` vai criá-lo. Se ele já existir, o comando vai falhar.

Se o PostgreSQL estiver rodando em outro servidor ou porta, adicione:

pg\_dump \-h host \-p porta \-U usuario \-d nome\_do\_banco \-F d \-f \<caminho/do/diretorio\>

###### 

###### *Restaurando o banco no diretório:*

pg\_restore \-h host \-p porta \-U usuario \-d banco\_destino \-F d caminho/do/diretorio

4. ##### Backup .tar:

	O backup .**tar** cria um único arquivo de dump no padrão TAR (um formato de empacotamento clássico do Unix). Diferente do formato de diretório (-Fd), que gera múltiplos arquivos, o .tar agrupa tudo em um só, mantendo a estrutura de dados e metadados organizados, mas sem compactação automática – o que significa que você pode compactá-lo manualmente depois, se necessário (gerando um .tar.gz, por exemplo). Esse formato é **mais flexível que o custom** (-Fc) em termos de compatibilidade entre versões do PostgreSQL, mas menos eficiente que o formato de diretório para bancos muito grandes, já que **não suporta paralelismo nativo** durante a restauração.

###### *Criação do backup:*

pg\_dump \-h host \-p porta \-U usuario \-d nome\_do\_banco \-F t \-f caminho/arquivo.tar

Explicação dos parâmetros:

* \-h host → Define o host da conexão do PostgreSQL onde sera realizado o backup.  
* \-p porta→ Define o host da conexão do PostgreSQL onde sera realizado o backup.  
* \-U usuario → Define o usuário do PostgreSQL que realizará o backup.  
* \-F t → Define o formato **.tar**.  
* \-f backup.dump → Nome do diretório que será o dump. Atenção, esse diretório **não deve existir previamente** — o `pg_dump` vai criá-lo. Se ele já existir, o comando vai falhar.

###### *Restaurando .tar*

pg\_restore \-h host \-p porta \-U usuario \-d banco\_destino \-F t caminho/do/arquivo.tar

#### Parâmetros do pg\_dump:

1. ##### Parâmetros de Controle do Backup:

   #####  

   Utilizamos esse parâmetro para selecionar tabelas ou esquemas específicos e omitir dados  estrutura:  
     
   Selecionando Tabelas ou Esquemas Específicos:  
* \-t tabela\_nome → Faz backup apenas de uma tabela específica.  
  pg\_dump \-U usuario \-d nome\_do\_banco \-t minha\_tabela \-F p \-f tabela.sql  
    
* \-n esquema\_nome → Faz backup apenas de um esquema específico.  
  pg\_dump \-U usuario \-d nome\_do\_banco \-n meu\_esquema \-F c \-f esquema.dump  
  Omitindo Dados ou Estrutura:  
* \-s (**Schema-Only**) → Salva apenas a estrutura do banco (sem dados).  
  pg\_dump \-U usuario \-d nome\_do\_banco \-s \-F p \-f estrutura.sql  
* \-a (**Data-Only**) → Salva apenas os dados (sem estrutura).  
  pg\_dump \-U usuario \-d nome\_do\_banco \-a \-F p \-f dados.sql

2. ##### Parâmetros de Performance: 

     
   Se o banco for grande, podemos dividir o backup em múltiplas threads para maior velocidade:

pg\_dump \-U usuario \-d nome\_do\_banco \-F d \-j 4 \-f backup\_dir

* \-j 4 → Usa 4 threads para acelerar a exportação.  
* Funciona **apenas no formato \-F d** **(diretório)**.  
*   
* Compressão do Backup (`-Z`) se o backup for muito grande, para compactá-lo diretamente:  
  pg\_dump \-U usuario \-d nome\_do\_banco \-F c \-Z 9 \-f backup.dump  
* \-Z \[0-9\] → Define o nível de compressão (0 \= sem compressão, 9 \= máximo).

3. ##### Parâmetros para Segurança e confiabilidade:

Por padrão, o pg\_dump pede a senha do usuário. Para evitar isso:  
PGPASSWORD="minha\_senha" pg\_dump \-U usuario \-d nome\_do\_banco \-F c \-f backup.dump

* Ou salve a senha no arquivo .pgpass para evitar expô-la no terminal.

4. ##### Ignorando Erros (\--ignore-version):

Se houver diferenças entre versões do PostgreSQL, pode ser necessário ignorar avisos de compatibilidade:

pg\_dump \-U usuario \-d nome\_do\_banco \--ignore-version \-F c \-f backup.dump

5. ##### Outros Parâmetros Úteis:

| \-a | Dump only the data, not the schema |
| :---- | :---- |
| \-s | Dump only the schema, no data |
| \-c | Drop database before recreating |
| \-C | Create database before restoring |
| \-t | Dump the named table(s) only |
| \-F | Format (c: custom, d: directory, t: tar) |

![][image6]

#### Documentação:

[**https://www.postgresql.org/docs/current/app-pgdump.html**](https://www.postgresql.org/docs/current/app-pgdump.html)

## Backup físico

O backup físico é uma cópia exata dos arquivos do banco de dados que estão armazenados no sistema de arquivos do servidor. Em vez de extrair os dados e exportá-los como comandos SQL, ele copia diretamente os arquivos binários que contêm todas as informações do banco de dados. Isso garante que a restauração seja rápida e que todas as configurações e estados do banco sejam preservados.  
No PostgreSQL, o backup físico é geralmente feito com a ferramenta **`pg_basebackup`**, que cria uma cópia completa do diretório de dados do banco de dados.  
Outra forma de backup físico é copiar manualmente o diretório data do PostgreSQL, mas isso só é seguro se o banco estiver parado ou se for usado em conjunto com os logs de transação (WAL logs).

**Características do Backup Físico**

* Garante uma cópia exata do banco de dados, incluindo arquivos de sistema e logs de transação.  
* A restauração é mais rápida, pois não precisa recriar os dados a partir de comandos SQL.  
* Só pode ser restaurado na **mesma versão do PostgreSQL** e com a mesma configuração do servidor.  
* Inclui todas as configurações do banco, como permissões, índices e configurações avançadas.

### Realizando o backup físico:

[https://www.postgresql.org/docs/current/app-pgbasebackup.html](https://www.postgresql.org/docs/current/app-pgbasebackup.html)  
(escrever depois)

## Log de Transação: 

	

## Tipos de backup:

	Ao planejar políticas de backup para o PostgreSQL, é essencial entender os diferentes tipos de backup disponíveis e como cada um deles pode ser aplicado para maximizar a proteção dos dados, minimizando o tempo de recuperação e o uso de recursos. Exploraremos os três principais tipos de backup no PostgreSQL: completo (full), diferencial e incremental, e a melhor abordagem para diferentes cenários de negócios.

### 	Backup Completo:

O backup completo é o tipo mais básico e abrangente de backup. Ele cria uma cópia exata de todos os dados armazenados no banco de dados, incluindo todas as tabelas, índices, funções e outros objetos. O backup Completo é a forma mais comum no pg\_dump, sendo feito dessa forma:

pg\_dump \-U usuario \-d nome\_do\_banco \-F c \-f backup.dump

* O backup completo é ideal para situações em que você deseja ter uma cópia completa do banco de dados como ponto de partida para restaurações posteriores. Também é recomendado para ambientes que não possuem grandes volumes de dados ou para aqueles em que a frequência de alterações é baixa.

###  Backup diferencial:

O backup diferencial armazena apenas as mudanças que ocorreram desde o último backup completo, reduzindo significativamente o tempo necessário para realizar o backup e o espaço utilizado.  
As vantagens de usar o backup diferencial é a economia de espaço pois requer menos espaço de armazenamento do que um backup completo, armazenando apenas as mudanças feitas desde o último backup total, além do tempo do menor tempo de execução em comparação com backups completos, já que apenas os dados alterados são salvos. Porém devemos estar atentos pois ele depende do backup completo mais recente e todos os backups diferenciais subsequentes.

* O backup diferencial é útil para ambientes onde as mudanças são frequentes, mas não justificam a realização de um backup completo toda vez. É uma boa estratégia quando o objetivo é encontrar um equilíbrio entre o tempo de backup e a quantidade de dados armazenados.

### 	Backup Incremental: 

O backup incremental é ainda mais eficiente do que o backup diferencial quando se trata de economizar espaço e tempo porque ele salva apenas as alterações feitas desde o último backup, seja ele completo, diferencial ou incremental, contendo apenas um subconjunto muito pequeno dos dados, tornando-o extremamente eficiente em termos de espaço.  
Como o volume de dados copiado é menor, o impacto sobre o desempenho do banco de dados durante o processo de backup é reduzido.   
Porém também devemos estar atentos com a complexidade na restauração. A Restauração a partir de backups incrementais pode ser complexa, pois requer o último backup completo e todos os backups incrementais feitos desde então. O que pode tornar o processo de restauração mais demorado e sujeito a falhas se qualquer parte da cadeia de backups estiver corrompida ou ausente.

* O backup incremental geralmente é usado em ambientes onde há uma grande quantidade de transações diárias e é necessário minimizar o impacto dos backups no desempenho do banco de dados. O backup incremental é especialmente adequado para ambientes com uma alta frequência de atualizações.

### Resumo dos tipos de backups:

![][image7][https://www.alura.com.br/artigos/politicas-backup-postgresql](https://www.alura.com.br/artigos/politicas-backup-postgresql)

# Usuários:

Usuários são úteis para gerenciar o acesso e as permissões no banco de dados. Cada usuário pode ter diferentes privilégios, como ler, escrever ou administrar dados, ajudando a manter a segurança e o controle. Por exemplo, você pode criar usuários com permissões limitadas para realizar apenas consultas ou dar acesso total a um administrador.

1. Para criar um usuario:  
   **CREATE USER nome\_do\_usuario WITH PASSWORD 'senha';**

2. Alterar a senha de um usuario:  
   **ALTER USER nome\_do\_usuario WITH PASSWORD 'nova\_senha';**

3. Conceder permissões a um usuário (como acesso a um banco de dados):  
   **GRANT ALL PRIVILEGES ON DATABASE nome\_do\_banco TO nome\_do\_usuario;**

4. Revogar permissões:  
   **REVOKE ALL PRIVILEGES ON DATABASE nome\_do\_banco FROM nome\_do\_usuario;**

5. Excluir um usuario:  
   **DROP USER nome\_do\_usuario;**  
   
