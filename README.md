# Laboratório: Gerenciando usuários e permissões com o IAM

Este laboratório prático foca na introdução e configuração do AWS Identity and Access Management (IAM). Você aprenderá a gerenciar o acesso aos recursos da AWS criando políticas de senha, explorando usuários e grupos pré-existentes, atribuindo permissões através de grupos e validando essas permissões em cenários reais de login.

## Objetivos

- Configurar uma política de senhas forte para a conta AWS.
- Analisar usuários, grupos e políticas do IAM existentes.
- Entender a estrutura de políticas JSON (Effect, Action, Resource).
- Atribuir usuários a grupos específicos para conceder permissões (RBAC).
- Testar e validar permissões de acesso para serviços como Amazon S3 e Amazon EC2.

## Descrição do Cenário

O laboratório simula um ambiente corporativo com três perfis de usuários distintos, cada um necessitando de níveis de acesso diferentes (Suporte S3, Suporte EC2 e Admin EC2). O objetivo é configurar o IAM para garantir que cada usuário tenha apenas as permissões necessárias para suas funções, seguindo o princípio do privilégio mínimo.

## 1. Configuração de Segurança da Conta

Antes de gerenciar usuários individuais, é crucial estabelecer uma linha de base de segurança para toda a conta.

### 1.1 Definir Política de Senhas

Nesta etapa, configuramos as regras de complexidade e rotação de senhas que se aplicam a todos os usuários IAM da conta. Isso inclui definir um comprimento mínimo, exigir caracteres especiais e configurar a expiração de senhas para garantir conformidade com boas práticas de segurança.

![Configuração da Política de Senha](assets/lab-iam-001.png)

## 2. Exploração de Usuários e Grupos

O ambiente de laboratório já possui usuários (`user-1`, `user-2`, `user-3`) e grupos (`EC2-Admin`, `EC2-Support`, `S3-Support`) criados, mas sem associações.

### 2.1 Analisar Permissões de Usuários

Ao inspecionar o `user-1`, observamos que ele não possui permissões diretas nem associação a grupos. A melhor prática na AWS é gerenciar permissões através de grupos (Role-Based Access Control) em vez de atribuir políticas diretamente a usuários individuais.

![Resumo do Usuário](assets/lab-iam-003.png)

### 2.2 Analisar Políticas de Grupo

Os grupos possuem políticas gerenciadas (como `AmazonEC2ReadOnlyAccess`) ou políticas "inline" (personalizadas).

- **EC2-Support:** Possui acesso de leitura ao EC2.
- **S3-Support:** Possui acesso de leitura ao S3.
- **EC2-Admin:** Possui uma política personalizada (`Customer inline`) permitindo iniciar e parar instâncias.

Abaixo, a visualização da estrutura JSON de uma política, detalhando o efeito (Allow/Deny), a ação e o recurso.

![Estrutura da Política JSON](assets/lab-iam-006.png)

## 3. Gerenciamento de Acesso (Atribuição de Grupos)

Agora, vamos operacionalizar o acesso movendo os usuários para seus respectivos grupos funcionais.

### 3.1 Adicionar Usuários aos Grupos

Realizamos as seguintes associações para conceder os privilégios corretos:

1. **user-1** adicionado ao grupo **S3-Support**.
2. **user-2** adicionado ao grupo **EC2-Support**.
3. **user-3** adicionado ao grupo **EC2-Admin**.

![Adicionando Usuário ao Grupo](assets/lab-iam-009.png)

Após a configuração, a visão geral dos grupos deve mostrar `1` usuário ativo em cada grupo.

![Visão Geral dos Grupos](assets/lab-iam-012.png)

## 4. Validação e Teste de Acesso

A etapa final consiste em fazer login com cada usuário para verificar se as permissões foram aplicadas corretamente (princípio do privilégio mínimo).

### 4.1 Teste do Suporte S3 (user-1)

O `user-1` consegue listar buckets do S3 com sucesso.
![Acesso S3 Permitido](assets/lab-iam-014.png)

No entanto, ao tentar acessar instâncias EC2, o acesso é negado, confirmando que o isolamento de permissões está funcionando.
![Acesso EC2 Negado](assets/lab-iam-015.png)

### 4.2 Teste do Suporte EC2 (user-2)

O `user-2` consegue visualizar as instâncias EC2, mas ao tentar realizar uma ação de modificação (como **Stop Instance**), a operação falha. Isso valida a permissão `ReadOnly`.

![Falha ao Parar Instância - Acesso Somente Leitura](assets/lab-iam-016.png)

### 4.3 Teste do Admin EC2 (user-3)

O `user-3`, possuindo a política de administração, consegue executar com sucesso a ação de **Stop Instance**, desligando a máquina virtual.

![Sucesso ao Parar Instância](assets/lab-iam-018.png)

## Conclusões e Aprendizados

Este laboratório demonstrou os fundamentos da segurança na AWS através do IAM. Os principais aprendizados incluem:

- **Políticas de Senha:** A segurança começa com políticas de senha robustas aplicadas em nível de conta.
- **Uso de Grupos:** É mais eficiente e seguro gerenciar permissões atribuindo usuários a grupos (Group-Level Permissions) do que atribuir políticas diretamente a usuários.
- **Políticas Gerenciadas vs. Inline:** Políticas gerenciadas pela AWS facilitam a manutenção, enquanto políticas inline permitem granularidade específica para casos de uso personalizados.
- **Princípio do Privilégio Mínimo:** Validamos que os usuários só conseguem realizar ações explicitamente permitidas; qualquer outra ação (como um usuário de S3 tentando acessar EC2) é negada por padrão.
