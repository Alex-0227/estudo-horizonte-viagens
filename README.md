# Estudo de caso
## Horizonte Viagens

Estudo de Caso: Transformação Digital na Agência Horizonte Viagens 
Como a Centralização de Dados Impulsionou a Eficiência e o Crescimento 

  Resumo Executivo 
  A agência de turismo "Horizonte Viagens", uma empresa em franca expansão, enfrentava 
  gargalos operacionais que ameaçavam sua escalabilidade e a qualidade do atendimento ao 
  cliente. A dependência de planilhas e documentos de texto descentralizados resultava em 
  ineficiência, erros de reserva e uma visão fragmentada do negócio. A implementação de um 
  sistema de banco de dados relacional centralizado foi a solução estratégica para unificar as 
  operações. Como resultado, a agência espera obteve um aumento expressivo na eficiência, 
  uma redução drástica nos erros operacionais e fortaleceu o relacionamento com os clientes, 
  estabelecendo uma base sólida para o crescimento futuro. 

  1. O Cenário: Crescimento Desordenado 
  A "Horizonte Viagens" consolidou-se no mercado por oferecer experiências de viagem 
  personalizadas. Com o aumento da demanda, seu volume de operações cresceu 
  exponencialmente. No entanto, sua infraestrutura de gestão de dados não acompanhou 
  essa evolução. A agência gerenciava todas as suas informações críticas — cadastros de 
  clientes, vendas de passagens aéreas e de ônibus, reservas de hotéis e a montagem de 
  pacotes de viagem — utilizando um conjunto de múltiplas planilhas e documentos de texto 
  isolados. O que antes era uma solução simples, tornou-se o principal obstáculo para o 
  crescimento da empresa. 

  2. Os Problemas: As Consequências da Fragmentação 
  A falta de um sistema centralizado gerou uma série de problemas críticos que impactavam 
  diretamente a produtividade, a lucratividade e a reputação da agência: 
  ● Dados de clientes duplicados e inconsistentes: Sem um repositório único, o 
  mesmo cliente era frequentemente cadastrado várias vezes com informações 
  conflitantes, dificultando a comunicação e a criação de um marketing direcionado. 
  ● Dificuldade para ver o histórico de um cliente: Os agentes de viagem não 
  conseguiam acessar facilmente o histórico de compras e as preferências de um 
  cliente. Isso resultava na perda de oportunidades para oferecer novos pacotes e 
  criava uma experiência de atendimento impessoal. 

  ● Lentidão para montar pacotes de viagem: A criação de um pacote personalizado 
  exigia a consulta manual a diversas planilhas (disponibilidade de voos, diárias de 
  hotéis, etc.), um processo lento e sujeito a falhas que aumentava o tempo de espera 
  do cliente. 

  ● Erros operacionais: O problema mais grave era a ocorrência de erros, como 
  vender uma passagem ou uma diária de hotel que não estava mais disponível 
  (overbooking), causando frustração nos clientes e prejuízos financeiros para a 
  agência. 

  ● Incapacidade de gerar relatórios confiáveis: A gestão não conseguia extrair 
  dados consolidados para análise. Perguntas simples como "Qual o nosso destino 
  mais vendido?" ou "Qual a nossa receita mensal por tipo de serviço?" eram quase 
  impossíveis de responder com precisão, impedindo uma tomada de decisão 
  estratégica. 

  3. A Solução: Uma Fonte Única da Verdade 
  Para resolver esses desafios de forma definitiva, a solução proposta foi a criação e 
  implementação de um banco de dados relacional centralizado. O objetivo era construir 
  uma "fonte única da verdade" para todas as operações da agência, garantindo que toda a 
  equipe, do agente de viagens ao gestor, acessasse informações consistentes e em tempo 
  real. Este sistema integraria todos os módulos do negócio: gestão de clientes (CRM), 
  inventário de produtos (passagens e hospedagens) e processamento de vendas. 

  4. Os Benefícios: Resultados Mensuráveis 
  Após a implementação do novo sistema de banco de dados, a "Horizonte Viagens" deseja 
  experimentar uma transformação notável em suas operações. Os benefícios que ela espera 
  obter de forma imediata e impactante, são: 

  ● Aumento da Eficiência: O tempo necessário para consultar dados de clientes e 
  montar pacotes de viagem sejam drasticamente reduzidos. Os processos se 
  tornarão mais ágeis, permitindo que os agentes atendam mais clientes com maior 
  qualidade. 

  ● Redução Drástica de Erros: Com a validação de dados em tempo real, os casos 
  de overbooking e outros erros de agendamento serão praticamente eliminados, 
  aumentando a confiabilidade dos serviços prestados. 

  ● Melhora no Atendimento Personalizado: Com acesso instantâneo ao histórico e 
  às preferências dos clientes, a equipe passará a oferecer produtos e serviços muito 
  mais alinhados às suas expectativas, aumentando a satisfação e a fidelidade. 
  ● Base Sólida para o Crescimento: O sistema centralizado não apenas resolverá os 
  problemas atuais, mas também criará uma infraestrutura escalável, pronta para 
  suportar a expansão dos negócios, a adição de novos serviços e a futura integração 
  com uma plataforma de vendas online. 

  ● Inteligência de Negócio: A capacidade de gerar relatórios precisos e instantâneos 
  dará à gestão uma visão clara do desempenho da empresa, permitindo a tomada de 
  decisões estratégicas baseadas em dados concretos. 
  Estrutura do Banco de Dados: Horizonte Viagens 
  Depois de entender o problema, foram criadas as seguintes entidades, normalizações e 
  modelo lógico das tabelas:

## Modelo Conceitual

<p align="center">
    <img src="diagrama-horizonte-viagens.drawio.png">
</p>

## Normalizações

<p align="center">
    <img src="normalizacao0.png">
</p>

## 1ª Normalização

<p align="center">
    <img src="normalizacao1.png">
</p>

## 2ª Normalização

<p align="center">
    <img src="normalizacao2.png">
</p>

## 3ª Normalização

<p align="center">
    <img src="normalizacao3.png">
</p>

## Modelo Lógico 

### Diagrama do modelo Lógico

## 1ª Normalização

<p align="center">
    <img src="modelo-conceitual-horizonte-1.png">
</p>

### modelo de Entidade Relacional - Modelo lógico

<p align="center">
    <img src="modelo-conceitual-horizonte-2.png">
</p>

## modelo Fisico

``` sql
-- MySQL Script generated by MySQL Workbench
-- Fri Jul  3 09:57:32 2026
-- Model: New Model    Version: 1.0
-- MySQL Workbench Forward Engineering

SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0;
SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0;
SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION';

-- -----------------------------------------------------
-- Schema horizonteviagensdb
-- -----------------------------------------------------

-- -----------------------------------------------------
-- Schema horizonteviagensdb
-- -----------------------------------------------------
CREATE SCHEMA IF NOT EXISTS `horizonteviagensdb` DEFAULT CHARACTER SET utf8 ;
USE `horizonteviagensdb` ;

-- -----------------------------------------------------
-- Table `horizonteviagensdb`.`Cliente`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `horizonteviagensdb`.`Cliente` (
  `codigo_cliente` INT NOT NULL,
  `nome_cliente` VARCHAR(60) NOT NULL,
  `cpf_cliente` VARCHAR(11) NOT NULL,
  `tel_cliente` VARCHAR(15) NOT NULL,
  `email_cliente` VARCHAR(60) NULL,
  `cep_cliente` VARCHAR(8) NOT NULL,
  `endereco_cliente` VARCHAR(50) NOT NULL,
  `data_nasc_cliente` DATE NOT NULL,
  `sexo_cliente` ENUM("Masculino", "Feminino") NULL,
  `genero_cliente` VARCHAR(30) NULL,
  `etnia_cliente` VARCHAR(30) NOT NULL,
  `nome_social_cliente` VARCHAR(60) NULL,
  `estado_civil_cliente` VARCHAR(30) NOT NULL,
  `data_cadastro_cliente` DATE NULL DEFAULT current_timestamp(),
  PRIMARY KEY (`codigo_cliente`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `horizonteviagensdb`.`Funcionario`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `horizonteviagensdb`.`Funcionario` (
  `codigo_funcionario` INT NOT NULL AUTO_INCREMENT,
  `nome_funcionario` VARCHAR(60) NOT NULL,
  `cpf_funcionario` VARCHAR(11) NOT NULL,
  `tel_funcionario` VARCHAR(15) NOT NULL,
  `email_funcionario` VARCHAR(60) NOT NULL,
  `cep_funcionario` VARCHAR(8) NOT NULL,
  `endereco_funcionario` VARCHAR(50) NOT NULL,
  `data_nasc_funcionario` VARCHAR(45) NULL,
  `sexo_funcionario` ENUM("Masculino", "Feminino", "Outros") NULL,
  `genero_funcionario` VARCHAR(30) NOT NULL,
  `etnia_funcionario` VARCHAR(30) NOT NULL,
  `nome_social_funcionario` VARCHAR(60) NOT NULL,
  `estado_civil_funcionario` VARCHAR(30) NOT NULL,
  `rg_funcionario` VARCHAR(11) NOT NULL,
  `certificado_funcionario` VARCHAR(12) NULL,
  `certidao_casamento_funcionario` VARCHAR(30) NOT NULL,
  `titulo_eleitor_funcionario` VARCHAR(11) NOT NULL,
  `certidao_nasc_filho_funcionario` VARCHAR(30) NOT NULL,
  `data_admissao_funcionario` DATE NOT NULL,
  `data_demissao_funcionario` DATE NULL,
  `escolaridade_funcionario` ENUM("Fundamental", "Medio", "Outros") NULL,
  `pis_funcionario` VARCHAR(11) NOT NULL,
  `carteira_trabalho` VARCHAR(11) NOT NULL,
  `cargos varchar(30)` VARCHAR(45) NOT NULL,
  `salario` DECIMAL(7,2) NOT NULL,
  PRIMARY KEY (`codigo_funcionario`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `horizonteviagensdb`.`Destino`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `horizonteviagensdb`.`Destino` (
  `codigo_destino` INT NOT NULL AUTO_INCREMENT,
  `cidade_destino` VARCHAR(60) NOT NULL,
  `estado_destino` VARCHAR(60) NOT NULL,
  `pais_destino` VARCHAR(60) NOT NULL,
  PRIMARY KEY (`codigo_destino`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `horizonteviagensdb`.`Categoria Turismo`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `horizonteviagensdb`.`Categoria Turismo` (
  `codigo_categoria` INT NOT NULL AUTO_INCREMENT,
  `hotel` VARCHAR(60) NOT NULL,
  `seguro` VARCHAR(60) NOT NULL,
  `preco` DECIMAL(7,2) NOT NULL,
  `voo` VARCHAR(60) NOT NULL,
  `cruzeiro` VARCHAR(60) NOT NULL,
  `passeio` VARCHAR(60) NOT NULL,
  PRIMARY KEY (`codigo_categoria`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `horizonteviagensdb`.`Fornecedores`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `horizonteviagensdb`.`Fornecedores` (
  `codigo_fornecedor` INT NOT NULL AUTO_INCREMENT,
  `nome_fornecedor` VARCHAR(60) NOT NULL,
  `telefone_fornecedor` VARCHAR(60) NOT NULL,
  `email_fornecedor` VARCHAR(60) NOT NULL,
  `site_fornecedor` VARCHAR(60) NOT NULL,
  `cidade_fornecedor` VARCHAR(60) NOT NULL,
  `pais_fornecedor` VARCHAR(60) NOT NULL,
  `tipo_fornecedor` ENUM("Aéreo", "Hotel", "Seguro", "Locadora", "Passeio", "Cruzeiro", "Operadora", "Receptivo") NOT NULL,
  PRIMARY KEY (`codigo_fornecedor`),
  UNIQUE INDEX `telefone_fornecedor_UNIQUE` (`telefone_fornecedor` ASC) VISIBLE,
  UNIQUE INDEX `email_fornecedor_UNIQUE` (`email_fornecedor` ASC) VISIBLE,
  UNIQUE INDEX `site_fornecedor_UNIQUE` (`site_fornecedor` ASC) VISIBLE,
  UNIQUE INDEX `cidade_fornecedor_UNIQUE` (`cidade_fornecedor` ASC) VISIBLE,
  UNIQUE INDEX `pais_fornecedor_UNIQUE` (`pais_fornecedor` ASC) VISIBLE)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `horizonteviagensdb`.`Produtos Turisticos`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `horizonteviagensdb`.`Produtos Turisticos` (
  `codigo_produtos_turisticos` INT NOT NULL AUTO_INCREMENT,
  `codigo_categoria` INT NOT NULL,
  `codigo_fornecedor` INT NOT NULL,
  `descricao_produto` TEXT NOT NULL,
  `preco_produto` DECIMAL(7,2) NOT NULL,
  `destino_produto` VARCHAR(60) NOT NULL,
  `data_inicio` DATETIME NOT NULL,
  `data_fim` DATETIME NOT NULL,
  `capacidade_produto` INT NOT NULL,
  `stats_produto` ENUM("Disponivel", "Indisponivel") NULL,
  `data_cadastro` DATE NULL,
  PRIMARY KEY (`codigo_produtos_turisticos`),
  INDEX `fk_Produtos Turisticos_Categoria Turismo1_idx` (`codigo_categoria` ASC) VISIBLE,
  INDEX `fk_Produtos Turisticos_Fornecedores1_idx` (`codigo_fornecedor` ASC) VISIBLE,
  CONSTRAINT `fk_Produtos Turisticos_Categoria Turismo1`
    FOREIGN KEY (`codigo_categoria`)
    REFERENCES `horizonteviagensdb`.`Categoria Turismo` (`codigo_categoria`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_Produtos Turisticos_Fornecedores1`
    FOREIGN KEY (`codigo_fornecedor`)
    REFERENCES `horizonteviagensdb`.`Fornecedores` (`codigo_fornecedor`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `horizonteviagensdb`.`Itens da Reserva`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `horizonteviagensdb`.`Itens da Reserva` (
  `codigo_itens_da_reserva` INT NOT NULL AUTO_INCREMENT,
  `codigo_produtos_turisticos` INT NOT NULL,
  `codigo_reserva` INT NOT NULL,
  `codigo_pagamento` INT NOT NULL,
  `codigo_funcionario` INT NOT NULL,
  `subtotal` DECIMAL(7,2) NOT NULL,
  `quantidade` INT NOT NULL,
  `desconto` DECIMAL(4,2) NULL,
  PRIMARY KEY (`codigo_itens_da_reserva`),
  INDEX `fk_Itens da Reserva_Produtos Turisticos1_idx` (`codigo_produtos_turisticos` ASC) VISIBLE,
  CONSTRAINT `fk_Itens da Reserva_Produtos Turisticos1`
    FOREIGN KEY (`codigo_produtos_turisticos`)
    REFERENCES `horizonteviagensdb`.`Produtos Turisticos` (`codigo_produtos_turisticos`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `horizonteviagensdb`.`Pagamento`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `horizonteviagensdb`.`Pagamento` (
  `codigo_pagamento` INT NULL AUTO_INCREMENT,
  `codigo_produtos_turisticos` INT NOT NULL,
  `forma_pagamento` ENUM("Pix", "Debito", "Credito", "Voucher") NOT NULL,
  `informacao_cartao` VARCHAR(255) NULL,
  `total_pagamento` DECIMAL(7,2) NOT NULL,
  `valor_recebido` DECIMAL(7,2) NOT NULL,
  `numeros_parcelas` INT NOT NULL,
  `valor_parcela` DECIMAL(5,2) NOT NULL,
  `status_pagamento` VARCHAR(60) NOT NULL,
  PRIMARY KEY (`codigo_pagamento`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `horizonteviagensdb`.`Reservas`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `horizonteviagensdb`.`Reservas` (
  `codigo_reservas` INT NOT NULL AUTO_INCREMENT,
  `codigo_pagamento` INT NOT NULL,
  `codigo_itens_da_reserva` INT NOT NULL,
  `codigo_cliente` INT NOT NULL,
  `codigo_destino` INT NOT NULL,
  `codigo_funcionario` INT NOT NULL,
  `data_hora` DATETIME NULL,
  `local_reserva` VARCHAR(30) NOT NULL,
  `status_reserva` TEXT NOT NULL,
  `codigo_destino` INT NOT NULL,
  PRIMARY KEY (`codigo_reservas`),
  INDEX `fk_Reservas_Cliente_idx` (`codigo_cliente` ASC) VISIBLE,
  INDEX `fk_Reservas_Destino1_idx` (`codigo_destino` ASC) VISIBLE,
  INDEX `fk_Reservas_Itens da Reserva1_idx` (`codigo_itens_da_reserva` ASC) VISIBLE,
  INDEX `fk_Reservas_Funcionario1_idx` (`codigo_funcionario` ASC) VISIBLE,
  INDEX `fk_Reservas_Pagamento1_idx` (`codigo_pagamento` ASC) VISIBLE,
  CONSTRAINT `fk_Reservas_Cliente`
    FOREIGN KEY (`codigo_cliente`)
    REFERENCES `horizonteviagensdb`.`Cliente` (`codigo_cliente`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_Reservas_Destino1`
    FOREIGN KEY (`codigo_destino`)
    REFERENCES `horizonteviagensdb`.`Destino` (`codigo_destino`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_Reservas_Itens da Reserva1`
    FOREIGN KEY (`codigo_itens_da_reserva`)
    REFERENCES `horizonteviagensdb`.`Itens da Reserva` (`codigo_itens_da_reserva`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_Reservas_Funcionario1`
    FOREIGN KEY (`codigo_funcionario`)
    REFERENCES `horizonteviagensdb`.`Funcionario` (`codigo_funcionario`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_Reservas_Pagamento1`
    FOREIGN KEY (`codigo_pagamento`)
    REFERENCES `horizonteviagensdb`.`Pagamento` (`codigo_pagamento`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;

```