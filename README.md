# Higor Beleza
 
**Engenheiro Backend · Java · Pagamentos & Pix**
 
Desenvolvo sistemas backend para pagamentos: transferências Pix, autorização de cartão e fluxos orientados a eventos com Kafka.
Meu foco são os problemas que importam quando dinheiro se move: idempotência, consistência entre serviços, liquidação assíncrona e fronteiras de domínio bem definidas.
 
## Com o que trabalho
 
- **Pagamentos:** Pix (tipos de chave DICT, liquidação assíncrona), fluxos de autorização de cartão, comunicação com emissor/adquirente, códigos de resposta
- **Arquitetura:** Hexagonal (ports & adapters), microsserviços, arquitetura orientada a eventos, modelagem C4
- **Confiabilidade:** chaves de idempotência, locks distribuídos, processamento at-least-once, máquinas de estado de transação
- **Stack:** Java 21, Spring Boot, Apache Kafka, PostgreSQL, Redis, Docker
<p>
  <img src="https://skillicons.dev/icons?i=java,spring,kafka,postgres,redis,mysql,docker,linux,git" />
</p>

## Projetos em destaque
 
### [PixFlow](https://github.com/beeleza/pixflow)
Backend de processamento de transferências Pix. A transferência é registrada como `PENDING`, enviada à rede Pix via Kafka e liquidada como `COMPLETED` ou `FAILED` conforme a resposta.
- Arquitetura hexagonal: domínio sem dependência de framework e casos de uso que dependem apenas de portas
- Idempotência com lock no Redis (`SET NX` + TTL) e PostgreSQL como fonte da verdade
- Suporte a chaves CPF, CNPJ, e-mail, telefone e aleatória
- `Java 21` `Spring Boot` `Kafka (KRaft)` `PostgreSQL` `Redis` `Docker Compose`
### [Autorizador de Transações com Cartão](https://github.com/beeleza/autorizador-de-transacoes-com-cartao) · *em desenvolvimento*
Autorizador inspirado em switches de adquirentes como Cielo e PagBank. Valida a compra, aplica regras antifraude, consulta o emissor e devolve códigos de resposta no padrão de mercado.
- `Java` `Spring Boot`
## Contato
 
[![LinkedIn](https://img.shields.io/badge/LinkedIn-higor--beleza--dev-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/higor-beleza-dev/)
[![Email](https://img.shields.io/badge/Email-higorbeleza.dev%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:higorbeleza.dev@gmail.com)
 
