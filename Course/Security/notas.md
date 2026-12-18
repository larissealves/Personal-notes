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

Decide what the AI is allowed to do, and set a gate that requires human approval to proceed:
1. AI may create local code and commits, but cannot push proposed changes externally (that requires a human)
2. AI may also push proposed changes externally for external review, but may not merge that pull/merge request into the "main branch" (that requires a human)


Like any computer system, an AI’s effectiveness depends on its input. This means that if you prepare the software (its code and documentation) to be easier for an AI to analyze, the results are likely to be much better.
> Therefore, improve the code and its documentation wherever they currently lack important, relevant information.
This means adding information where appropriate, such as type declarations, inline comments, documentation, and relevant specifications


*Include an “AGENTS.md” file that describes the project for agents*

> Claude: https://claude.com/resources/articles/using-llms-to-secure-source-code

> mozilla: https://hacks.mozilla.org/2026/05/behind-the-scenes-hardening-firefox/