<!DOCTYPE html>
<html lang="pt-BR">
<body>

  <h1>Plano e Estratégia de Testes Adaptada</h1>
  <p><em>Baseado na ISO-29119-3</em></p>

  <h2>1. Épico e Estimativa Geral de Esforço em Testes</h2>
  <p>
    A gestão de usuários deve contemplar os processos de cadastro e autenticação de usuários previamente registrados. Após a autenticação, o sistema deverá permitir a consulta à lista de usuários cadastrados, bem como o acesso aos detalhes de um usuário específico.
  </p>
  <p><strong>Estimativa de esforço:</strong> até 14 horas</p>

  <h2>2. User Stories e Estimativa de Esforço em Testes</h2>
  <p>Abaixo estão as user stories criadas e o esforço estimado para cada uma:</p>
  <table>
    <thead>
      <tr>
        <th>Código</th>
        <th>Descrição</th>
        <th>Esforço</th>
      </tr>
    </thead>
    <tbody>
      <tr><td>US01</td><td>Cadastro de um novo usuário</td><td>2</td></tr>
      <tr><td>US02</td><td>Login do usuário</td><td>6</td></tr>
      <tr><td>US03</td><td>Consulta dos dados de usuários</td><td>6</td></tr>
    </tbody>
  </table>

  <h2>3. Condições de Teste e Camadas</h2>

  <h3>US01: Cadastro de um novo usuário</h3>
  <table>
    <thead>
      <tr>
        <th>ID</th>
        <th>Condição</th>
        <th>Resultado Esperado</th>
        <th>Camada</th>
      </tr>
    </thead>
    <tbody>
      <tr><td>C1</td><td>Cadastro campos obrigatórios preenchidos</td><td>Usuário cadastrado</td><td>API</td></tr>
      <tr><td>C2</td><td>Cadastro com dados inválidos</td><td>Usuário não pode ser cadastrado</td><td>API</td></tr>
      <tr><td>C3</td><td>Cadastro de usuário já existente</td><td>Usuário não pode ser cadastrado</td><td>API</td></tr>
    </tbody>
  </table>

  <h3>US02: Login do Usuário</h3>
  <table>
    <thead>
      <tr>
        <th>ID</th>
        <th>Condição</th>
        <th>Resultado Esperado</th>
        <th>Camada</th>
      </tr>
    </thead>
    <tbody>
      <tr><td>C4</td><td>Login com usuário e senha válido</td><td>Token deve ser gerado</td><td>API</td></tr>
      <tr><td>C5</td><td>Login com usuário e senha inválido</td><td>Erro deve ser retornado</td><td>API</td></tr>
      <tr><td>C6</td><td>Login com tipos inválidos</td><td>Erro deve ser retornado</td><td>API</td></tr>
    </tbody>
  </table>

  <h3>US03: Consulta dos dados de usuários</h3>
  <table>
    <thead>
      <tr>
        <th>ID</th>
        <th>Condição</th>
        <th>Resultado Esperado</th>
        <th>Camada</th>
      </tr>
    </thead>
    <tbody>
      <tr><td>C7</td><td>Consulta de usuários autenticado</td><td>Lista de usuários cadastrados deve ser retornada</td><td>API</td></tr>
      <tr><td>C8</td><td>Consulta de usuários sem autenticação</td><td>Erro deve ser retornado</td><td>API</td></tr>
      <tr><td>C9</td><td>Busca de um usuário específico com autenticação</td><td>Detalhes do usuário deve ser exibido</td><td>API</td></tr>
      <tr><td>C10</td><td>Busca de um usuário específico sem autenticação</td><td>Erro deve ser retornado</td><td>API</td></tr>
      <tr><td>C11</td><td>Busca de um usuário inexistente</td><td>Erro deve ser retornado</td><td>API</td></tr>
    </tbody>
  </table>

  <h2>4. Missões de Teste Exploratório</h2>
  <p>Testar os verbos HTTP (GET, POST, PUT, DELETE) para validar o comportamento dos endpoints.</p>

  <h2>5. Testes Não-Funcionais</h2>
  <table>
    <thead>
      <tr>
        <th>Tipo</th>
        <th>Teste</th>
        <th>Resultado Esperado</th>
      </tr>
    </thead>
    <tbody>
      <tr><td>Carga</td><td>Testar como o login se comporta em um pico de 5000 acessos simultâneos.</td><td>p(95) &lt; 2000</td></tr>
    </tbody>
  </table>

  <h2>6. Automação de Testes</h2>
  <p>
    Os testes definidos na Seção 3 deverão ser automatizados, adotando a abordagem de <strong>Data Driven Testing</strong> como padrão.  
    Os testes da REST API serão desenvolvidos com os frameworks <strong>Mocha</strong>, <strong>Supertest</strong> e <strong>Chai</strong>.  
    A execução contínua será viabilizada por meio de <strong>GitHub Actions</strong>.  
    Testes de performance e carga também serão automatizados, mas executados fora do pipeline de CI.
  </p>

  <h2>7. Mapeamento dos Dados de Teste</h2>
  <p>Os dados de teste deverão estar mapeados no projeto de automação, localizados no diretório <code>test\fixtures</code>.</p>

  <h2>8. Defeitos Conhecidos</h2>
  <table>
    <thead>
      <tr>
        <th>ID</th>
        <th>Defeito</th>
        <th>Camada</th>
      </tr>
    </thead>
    <tbody>
      <tr><td></td><td></td><td></td></tr>
    </tbody>
  </table>

  <footer>
    Material extraído do curso <strong>Liderança em Testes de Software</strong> com Júlio de Lima. Saiba mais em <a href="https://www.juliodelima.com.br" target="_blank">www.juliodelima.com.br</a>.
  </footer>

</body>
</html>