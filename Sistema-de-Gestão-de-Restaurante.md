```mermaid
graph TD
    %% Atores
    Garcom([Garçom])
    Cozinha([Cozinha])
    Gerente([Gerente])

    %% Casos de uso - Garçom
    UC1(Login)
    UC2(Abrir mesa)
    UC3(Registrar pedido)
    UC4(Consultar pedidos da mesa)
    UC5(Alterar pedido)
    UC6(Solicitar fechamento)
    UC7(Registrar pagamento)

    %% Casos de uso - Cozinha
    UC8(Visualizar fila de pedidos)
    UC9(Atualizar status do pedido)
    UC10(Sinalizar falta de insumo)

    %% Casos de uso - Gerente
    UC11(Gerenciar cardápio)
    UC12(Gerenciar estoque)
    UC13(Gerar relatórios)
    UC14(Gerenciar funcionários)
    UC15(Auditar movimentações)

    %% Relacionamentos ator -> caso de uso
    Garcom --> UC1
    Garcom --> UC2
    Garcom --> UC3
    Garcom --> UC4
    Garcom --> UC5
    Garcom --> UC6
    Garcom --> UC7

    Gerente --> UC1
    Gerente --> UC2
    Gerente --> UC3
    Gerente --> UC4
    Gerente --> UC5
    Gerente --> UC6
    Gerente --> UC7
    Gerente --> UC11
    Gerente --> UC12
    Gerente --> UC13
    Gerente --> UC14
    Gerente --> UC15


    Cozinha --> UC8
    Cozinha --> UC9
    Cozinha --> UC10




    %% Relacionamentos entre casos de uso (com estereótipos)
    UC3 -.->|"<<include>>"| UC8
    UC9 -.->|"<<extend>>"| UC4