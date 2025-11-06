<!DOCTYPE html>
<html lang="pt-BR">
<body>

  <h1>Plano e Estratégia de Testes Adaptada</h1>
  <p><em>Baseado na ISO-29119-3</em></p>

  <h2>1. Épico e Estimativa Geral de Esforço em Testes</h2>
  <p>
    A gestão de treinos deve contemplar os processos de registro de treinos, consulta de treinos próprios e consulta de treinos pelo ID do usuário, bem como a exclusão de treinos. Todas as funcionalidades exigem que o usuário esteja autenticado no sistema.
  </p>
  <p><strong>Estimativa de esforço:</strong> até 18 horas</p>

  <h2>2. User Stories e Estimativa de Esforço em Testes</h2>
  <table>
    <thead>
      <tr>
        <th>Código</th>
        <th>Descrição</th>
        <th>Esforço</th>
      </tr>
    </thead>
    <tbody>
      <tr><td>US04</td><td>Registro de treino</td><td>8</td></tr>
      <tr><td>US05</td><td>Consulta de treinos próprios</td><td>3</td></tr>
      <tr><td>US06</td><td>Consulta de treinos pelo ID do usuário</td><td>4</td></tr>
      <tr><td>US07</td><td>Exclusão de treino</td><td>3</td></tr>
    </tbody>
  </table>

  <h2>3. Condições de Teste e Camadas</h2>

  <h3>US04: Registro de treino</h3>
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
      <tr><td>C12</td><td>Registro de treino válido e autenticado</td><td>Treino registrado</td><td>API</td></tr>
      <tr><td>C13</td><td>Registro de treino sem autenticação</td><td>Erro deve ser retornado</td><td>API</td></tr>
      <tr><td>C14</td><td>Registro de treino com dados inválidos</td><td>Erro deve ser retornado</td><td>API</td></tr>
      <tr><td>C15</td><td>Registro de treino sem campos obrigatórios</td><td>Erro deve ser retornado</td><td>API</td></tr>
    </tbody>
  </table>

  <h3>US05: Consulta de treinos próprios</h3>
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
      <tr><td>C16</td><td>Buscar meus treinos (autenticado)</td><td>Treinos retornados</td><td>API</td></tr>
      <tr><td>C17</td><td>Buscar meus treinos (sem autenticação)</td><td>Erro deve ser retornado</td><td>API</td></tr>
    </tbody>
  </table>

  <h3>US06: Consulta de treinos pelo ID do usuário</h3>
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
      <tr><td>C18</td><td>Buscar treinos de um usuário existente</td><td>Treinos retornados</td><td>API</td></tr>
      <tr><td>C19</td><td>Buscar treinos de um usuário existente sem autenticação</td><td>Erro deve ser retornado</td><td>API</td></tr>
      <tr><td>C20</td><td>Buscar treinos com dados inválidos</td><td>Erro deve ser retornado</td><td>API</td></tr>
      <tr><td>C21</td><td>Buscar treinos de um usuário não cadastrado</td><td>Lista vazia deve ser retornada</td><td>API</td></tr>
    </tbody>
  </table>

  <h3>US07: Exclusão de treino</h3>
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
      <tr><td>C22</td><td>Excluir treino existente com usuário autenticado</td><td>Treino removido</td><td>API</td></tr>
      <tr><td>C23</td><td>Excluir treino existente com usuário sem autenticação</td><td>Erro deve ser retornado</td><td>API</td></tr>
      <tr><td>C24</td><td>Excluir treino inexistente</td><td>Erro deve ser retornado</td><td>API</td></tr>
      <tr><td>C25</td><td>Excluir treino com dados inválidos</td><td>Erro deve ser retornado</td><td>API</td></tr>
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
      <tr><td>Carga</td><td>Testar como o registro de treinos se comporta em um pico de 5000 acessos simultâneos.</td><td>p(95) &lt; 2000</td></tr>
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