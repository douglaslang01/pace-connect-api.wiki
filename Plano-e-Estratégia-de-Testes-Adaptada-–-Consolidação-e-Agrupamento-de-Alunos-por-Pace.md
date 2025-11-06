<!DOCTYPE html>
<html lang="pt-BR">
<body>

  <h1>Plano e Estratégia de Testes Adaptada</h1>
  <p><em>Baseado na ISO-29119-3</em></p>

  <h2>1. Épico e Estimativa Geral de Esforço em Testes</h2>
  <p>
    A consolidação do pace deve calcular e atualizar o pace consolidado do aluno com base nos treinos completos dos últimos 30 dias.  
    Já o agrupamento de alunos por pace deve agrupar alunos automaticamente em grupos de pace semelhante, facilitando a formação de grupos de treino em intervalos de 30 segundos.  
    Todas as funcionalidades exigem que o usuário esteja autenticado no sistema.
  </p>
  <p><strong>Estimativa de esforço:</strong> até 16 horas</p>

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
      <tr><td>US08</td><td>Consolidação do Pace</td><td>8</td></tr>
      <tr><td>US09</td><td>Agrupamento de Alunos por Pace</td><td>8</td></tr>
    </tbody>
  </table>

  <h2>3. Condições de Teste e Camadas</h2>

  <h3>US08: Consolidação do Pace</h3>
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
      <tr><td>C26</td><td>Consolidação com treinos nos últimos 30 dias</td><td>Pace consolidado e pace do usuário atualizado</td><td>API</td></tr>
      <tr><td>C27</td><td>Sem treinos nos últimos 30 dias</td><td>Pace do usuário não pode ser modificado</td><td>API</td></tr>
      <tr><td>C28</td><td>Treinos incompletos</td><td>Treinos ignorados; pace atualizado com base nos completos</td><td>API</td></tr>
      <tr><td>C29</td><td>Usuário inexistente</td><td>Erro deve ser retornado</td><td>API</td></tr>
    </tbody>
  </table>

  <h3>US09: Agrupamento de Alunos por Pace</h3>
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
      <tr><td>C30</td><td>Agrupamento por pace</td><td>Alunos agrupados corretamente</td><td>API</td></tr>
      <tr><td>C31</td><td>Validação dos intervalos</td><td>Grupos com intervalo de 30 segundos</td><td>API</td></tr>
      <tr><td>C32</td><td>Sem autenticação</td><td>Erro deve ser retornado</td><td></td></tr>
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
      <tr><td>Carga</td><td>Agrupamento com pico de 5000 alunos</td><td>p(95) &lt; 2000</td></tr>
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
      <tr>
        <td>15</td>
        <td>[Bug] Sistema não está consolidando os treinos · Issue #15 · douglaslang01/pace-connect-api</td>
        <td>API</td>
      </tr>
    </tbody>
  </table>

  <footer>
    Material extraído do curso <strong>Liderança em Testes de Software</strong> com Júlio de Lima. Saiba mais em <a href="https://www.juliodelima.com.br" target="_blank">www.juliodelima.com.br</a>.
  </footer>

</body>
</html>