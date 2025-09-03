CREATE TABLE cliente (
    id_cliente INT PRIMARY KEY,
    nome VARCHAR(100),
    email VARCHAR(100),
    telefone VARCHAR(20)
);

CREATE TABLE conta (
    id_conta INT PRIMARY KEY,
    id_cliente INT,
    data_criacao DATE,
    FOREIGN KEY (id_cliente) REFERENCES cliente(id_cliente)
);

CREATE TABLE pessoa_fisica (
    id_conta INT PRIMARY KEY,
    cpf VARCHAR(11),
    data_nascimento DATE,
    FOREIGN KEY (id_conta) REFERENCES conta(id_conta)
);

CREATE TABLE pessoa_juridica (
    id_conta INT PRIMARY KEY,
    cnpj VARCHAR(14),
    razao_social VARCHAR(100),
    FOREIGN KEY (id_conta) REFERENCES conta(id_conta)
);

CREATE TABLE produto (
    id_produto INT PRIMARY KEY,
    nome VARCHAR(100),
    preco DECIMAL(10,2),
    estoque INT
);

CREATE TABLE pedido (
    id_pedido INT PRIMARY KEY,
    id_conta INT,
    data_pedido DATE,
    valor_total DECIMAL(10,2),
    FOREIGN KEY (id_conta) REFERENCES conta(id_conta)
);

CREATE TABLE item_pedido (
    id_item INT PRIMARY KEY,
    id_pedido INT,
    id_produto INT,
    quantidade INT,
    subtotal DECIMAL(10,2),
    FOREIGN KEY (id_pedido) REFERENCES pedido(id_pedido),
    FOREIGN KEY (id_produto) REFERENCES produto(id_produto)
);

CREATE TABLE pagamento (
    id_pagamento INT PRIMARY KEY,
    id_pedido INT,
    tipo_pagamento VARCHAR(50),
    status_pagamento VARCHAR(20),
    FOREIGN KEY (id_pedido) REFERENCES pedido(id_pedido)
);

CREATE TABLE entrega (
    id_entrega INT PRIMARY KEY,
    id_pedido INT,
    status_entrega VARCHAR(20),
    codigo_rastreio VARCHAR(50),
    FOREIGN KEY (id_pedido) REFERENCES pedido(id_pedido)
);
# dio-lab2
