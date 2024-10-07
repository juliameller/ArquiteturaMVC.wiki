# ARQUITETURA MVC
Autores: Julia Meller Mendes Silva e Ana Beatriz Meller Mendes Silva

**1 INTRODUÇÃO**

A arquitetura MVC (_Model-View-Controller_) é um dos padrões de design mais utilizados no desenvolvimento de software, sendo amplamente adotada em aplicações web e desktop. Ela organiza o sistema em três componentes principais — Modelo, Visão e Controlador — modularizando a apresentação, lógica de negócio e gerenciamento do fluxo da aplicação. Este artigo tem como objetivo explorar o funcionamento do padrão MVC, destacando suas principais vantagens e desvantagens na prática.

**2 FUNDAMENTAÇÃO TEÓRICA**

A arquitetura MVC foi proposta no final da década de 70 e implementada na Smalltalk, uma das primeiras linguagens orientadas a objetos (VALENTE, 2020). Essa arquitetura permite aos desenvolvedores gerenciarem aplicações complexas de forma eficiente, tornando-se uma escolha popular entre uma variedade de indústrias (NECULA, 2024). O padrão divide a aplicação em três componentes principais: Modelo, Visão e Controlador (Fig. 1), cada componente possui responsabilidades específicas, relacionadas ao domínio da aplicação, a exibição do estado da aplicação e a interação do usuário com o modelo e a visão (RAMÍREZ-NORIEGA et al., 2020). 

Figura 1 - Arquitetura MVC
 
![MVC](https://github.com/user-attachments/assets/d0ef01f9-33e8-4bfb-a4b0-6ab0eeaffb95)

Fonte: Adaptado de Kalelkar, Churi e Kalelkar (2014).

O modelo é responsável pela lógica de negócios e pelo gerenciamento dos dados da aplicação. Ele controla aspectos como validação, estado e sessão do sistema, além de notificar outros componentes quando há alterações nos dados. (KALELKAR, CHURI e KALELKAR, 2014; RAMÍREZ-NORIEGA et al., 2020).
A visão é responsável pela interface gráfica da aplicação, exibindo os dados do modelo de maneira adequada ao usuário. Ele renderiza as informações de acordo com as mudanças no modelo, atualizando a apresentação quando necessário. A visão pode recuperar os dados diretamente do modelo ou ser notificada quando houver alterações, garantindo que a interface sempre reflita o estado atual dos dados. Ela lida com a disposição de elementos como janelas, botões, menus e outros componentes visuais da aplicação. (VALENTE, 2020; DEY,2011)
O controlador é responsável pelo tratamento de eventos. Esses eventos podem ser acionados por um processo do sistema ou por um usuário interagindo com a interface, interpretando eventos gerados por dispositivos de entrada, como mouse e teclado. Ele traduz as ações do usuário em solicitações que o Modelo ou a Visão devem executar, como alterar o estado dos dados ou atualizar a interface gráfica. Um controlador aceita solicitações e prepara os dados para uma resposta (RAMÍREZ-NORIEGA et al., 2020; VALENTE, 2020).

**2.1 VANTAGENS**

Entre as principais vantagens da arquitetura MVC está a especialização do trabalho de desenvolvimento, permitindo que diferentes equipes se concentrem em aspectos específicos, um web designer ou desenvolvedor de interface de usuário (UI) pode trabalhar no design de páginas da web ou UI sem se preocupar com modelo ou lógica de negócios devido a modularização nesse tipo de arquitetura (VALENTE, 2020; KHAN e KHANAM, 2023). A modularidade do MVC também facilita a reutilização de componentes e permite manutenção e atualização mais eficientes da aplicação, além de suportar o desenvolvimento paralelo por equipes, reduzindo a interdependência entre os componentes e otimizando o tempo de desenvolvimento (KHAN e KHANAM, 2023).

**2.2 DESVANTAGENS**

As desvantagens da arquitetura MVC incluem um aumento significativo na complexidade, tornando difícil a implementação, especialmente em aplicações menores (SINGH et al, 2020). Além disso, possui um acoplamento entre a visão e o controlador, em que a visão da aplicação é limitada se o controlador não existir e vice-versa (DING, LIU e TANG, 2012).

**3 CONCLUSÃO**

A arquitetura MVC oferece uma série de benefícios, como a modularidade, separação de responsabilidades e suporte à especialização de equipes, o que a torna uma escolha adequada para projetos web e desktop complexos. No entanto, seu uso pode adicionar complexidade desnecessária em aplicações menores e introduzir desafios no gerenciamento de dependências entre componentes. Portanto, ao escolher esse padrão arquitetural, é crucial considerar a escala do projeto, a estrutura da equipe e os requisitos de manutenção, garantindo que as vantagens superem as desvantagens e que o MVC seja de fato a melhor opção.

**4 REFERÊNCIAS BIBLIOGRÁFICAS**

DEY, Tamal. A comparative analysis on modeling and implementing with MVC architecture. **International Journal of Computer Applications**, v. 1, p. 44-49, 2011.

DING, YueHua; LIU, ChangHua; TANG, YuXin. MVC Pattern Based on JAVA. **Applied Mechanics and Materials**, v. 198-199, p. 537–541, 2012. 

KALELKAR, Medha; CHURI, Prathamesh; KALELKAR, Deepa. Implementation of model-view-controller architecture pattern for business intelligence architecture. **International Journal of Computer Applications**, v. 102, n. 12, 2014.

KHAN, Sadik; KHANAM, Aaesha T. Study on MVC Framework for Web Development in PHP. **International Journal of Scientific Research in Computer Science, Engineering and Information Technology**, p. 414-419, 2023.

NECULA, Sabina. Exploring The Model-View-Controller (MVC) Architecture: A Broad Analysis of Market and Technological Applications. **Preprints**, 2024.

RAMÍREZ-NORIEGA, Alan et al. A software tool to generate a Model-View-Controller architecture based on the Entity-Relationship Model. In: **2020 8th International Conference in Software Engineering Research and Innovation (CONISOFT)**. IEEE, 2020. p. 57-63.

SINGH, Siddharth et al. MVC framework: a modern web application development approach and working. **International Research Journal of Engineering and Technology**, v. 7, n. 01, p. 51-55, 2020.

VALENTE, Marco Tulio. Engenharia de software moderna. **Princípios e Práticas para Desenvolvimento de Software com Produtividade**, v. 1, n. 24, 2020.

