-  manter as permissões de acesso e modificação minimas e de acordo com o necessário para usuários e aplicação; 
- verificar e garantir que os arquivos de desenvolvimentos, documentação e artefatos no geral não podem ser acssados por terceiros sem autorização;


- Não confiar nos dados e ações fornecidos pela interface do cliente. Toda e qualquer alteração importante precisa ser revalidada pelo servidor. 
    * Não confiar em ambiente que pode ser manipulado por usuários externos a aplicação;


- Aplicar Rate limiting pra evitar tentativas excessivas de acesso;

- Aplicar ações para casos de  Concurrency para evitar probles de 
    * TOCTOU (Time-of-Check to Time-of-Use): O sistema checa uma permissão ou estado (ex.: tamanho de arquivo, cota ou saldo) e só depois usa o recurso; se o estado muda nesse intervalo, ocorre desvio de segurança ou corrupção de dados.


WITH AI:

Having a threat model for a system’s deployed environment is important when using AI.
You need to interact with the AI, then review and refine its results, not simply take the AI-generated threat models as truth.

When creating or updating a threat model for a world with AI, consider the following:
1. Design for prevention and containment. If an attacker takes over one system, try to put in place prevention mechanisms to limit lateral movement
2. Strongly limit privileges
3. Strongly control the identity of all entities (human and non-human). Consider using continuous identification
4. Use layered defenses, so attackers must surmount multiple mechanisms to gain top privileges
5. Look at past vulnerabilities to identify patterns that could prevent success across whole categories of attacks
6. Specifically identify what is trusted (admins, specific config files, and so on). "These assumptions help separate non-exploitable bugs from actual exploits.
7. Include the threat model with the code (e.g., as THREAT_MODEL.md), so they can be updated simultaneously
8. Implement resiliency and rapid recovery 

> What is the most common cause of false positives in AI vulnerability reports? The model’s lack of a good understanding of the system trust boundaries

# Preparing the Sandbox
A key task when using an AI agent, especially when using AI to find and fix vulnerabilities, is to place the agents within a "sandbox" environment to isolate them from other systems. You need to take steps to protect both the:

• infrastructure running the AI agents - this includes the underlying operating systems.

• systems external to the AI agents - these may include an organization’s internal systems as well as systems run by other people and other organizations.


You need to match the AI sandbox isolation to your analysis threat model.