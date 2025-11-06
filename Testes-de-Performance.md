Abaixo você poderá visualizar os relatórios de teste de performance
## Login (Spike testing) - [Relatório de Login.html](https://github.com/user-attachments/files/23400724/K6-login-Spike.html)
    ```
    stages: [
        { duration: '1m', target: 250 }, 
        { duration: '30s', target: 0 }, 
    ],
    thresholds: {
        http_req_duration: ['p(95)<3000', 'max<6000'], // 95% das requisições devem ser respondidas em menos de 3000ms
        http_req_failed: ['rate<0.01'] // taxa de erro deve ser menor que 1%
    } 
    ```