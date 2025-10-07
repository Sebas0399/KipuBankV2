🏦 KipuBankV2

Autor: Antony Arguello

Licencia: MIT
Versión Solidity: 0.8.30

📖 Descripción

KipuBankV2 es un contrato bancario descentralizado que permite a los usuarios realizar depósitos y retiros tanto en ETH como en USDC.
El contrato utiliza Chainlink Oracles para obtener el precio actual de ETH/USD, lo que le permite convertir valores entre ETH y USDC de forma precisa y confiable.

Incluye:

Control de límites globales y capital máximo del banco.

Seguridad contra reentradas.

Administración restringida mediante propietario (Ownable).

Conversión dinámica entre ETH ↔ USDC usando Chainlink AggregatorV3Interface.

⚙️ Características principales

💰 Depósitos en ETH y USDC.

💸 Retiros con límite máximo en ETH (0.01 ETH).

🧮 Conversión ETH ↔ USDC en tiempo real vía Chainlink.

🏦 Límite global de depósitos y capital máximo configurables.

🔐 Protección anti-reentrancy con ReentrancyGuard.

👑 Administración restringida con Ownable.

🧩 Dependencias

El contrato depende de las siguientes librerías:

@openzeppelin/contracts

Ownable

ReentrancyGuard

SafeERC20

IERC20

@chainlink/contracts

AggregatorV3Interface

Instálalas con:

npm install @openzeppelin/contracts @chainlink/contracts

🧱 Variables principales
Variable	Tipo	Descripción
s_vault	mapping(address => mapping(address => uint256))	Almacena los saldos de cada usuario por token (ETH o USDC).
s_oracle	AggregatorV3Interface	Oráculo de precios ETH/USD.
i_usdc	IERC20	Token USDC utilizado.
s_depositLimit	uint256	Límite global de depósitos (en unidades USDC).
s_totalDeposits	uint256	Total acumulado de depósitos.
s_bankCapital	uint256	Capital máximo permitido.
WITHDRAW_LIMIT	uint256	Límite máximo de retiro en ETH (0.01 ether).
🚀 Funcionalidades
🪙 Depósitos
1. Depositar ETH
function depositETH() external payable


Permite depositar ETH en la bóveda personal.
Verifica el límite global de depósitos y el capital máximo del banco.

2. Depositar USDC
function depositUSDC(uint256 _usdcAmount) external


Permite depositar tokens USDC directamente en la bóveda personal.

💵 Retiros
1. Retirar ETH
function withdrawETH(uint256 _withdrawAmount) external


Permite retirar ETH con un límite máximo de 0.01 ETH por transacción.
Verifica saldo suficiente y previene ataques de reentrada.

2. Retirar USDC
function withdrawUSDC(uint256 _usdcAmount) external


Permite retirar USDC desde la bóveda personal.

📊 Consultas
Función	Descripción
contractBalanceInUSDC()	Retorna el balance total del contrato en unidades USDC.
viewETHBalance(address user)	Devuelve el saldo ETH del usuario convertido a USDC.
viewUSDCBalance(address user)	Devuelve el saldo del usuario en USDC.
⚙️ Funciones administrativas
Función	Descripción
setOracle(address _newOracle)	Actualiza la dirección del oráculo Chainlink.
setBankCapital(uint256 _newCapital)	Ajusta el capital máximo permitido.
setDepositLimit(uint256 _newLimit)	Ajusta el límite global de depósitos.

Solo el propietario del contrato puede ejecutarlas.

🧠 Seguridad

ReentrancyGuard: previene ataques de reentrada en depósitos y retiros.

Ownable: asegura que solo el propietario pueda modificar parámetros críticos.

Chainlink Oracle Validation: rechaza datos del oráculo si:

El precio es 0.

La actualización tiene más de 1 hora (ORACLE_HEARTBEAT = 3600 s).

🪙 Eventos
Evento	Descripción
SuccessfulDeposit(address user, address currency, uint256 amount)	Emite cuando un usuario realiza un depósito exitoso.
SuccessfulWithdrawal(address user, uint256 amount)	Emite cuando un usuario retira fondos.
OracleUpdated(address newOracle)	Emite cuando se actualiza el oráculo Chainlink.
⚠️ Errores personalizados
Error	Descripción
MoneyLimit(uint256, address, string)	Excede el límite máximo de retiro en ETH.
InsufficientBalance(uint256, address, string)	El usuario no tiene saldo suficiente.
GlobalLimit(uint256, string)	Se excedió el límite global de depósitos.
OracleCompromised()	El oráculo devolvió un precio inválido.
OracleOutdated()	El oráculo no se actualizó en más de 1 hora.
BankLimitReached(uint256)	Se alcanzó el capital máximo permitido.
WithdrawalFailed()	La transacción de retiro falló.
🧮 Conversión ETH ↔ USDC

La conversión utiliza el precio ETH/USD (8 decimales) del oráculo y el DECIMAL_FACTOR = 1e20 para ajustar entre:

ETH en wei (1e18)

USDC con 6 decimales

Precio ETH/USD con 8 decimales

convertedAmount = (ethAmount * price) / 1e20;

🧰 Requisitos

Solidity ^0.8.30

Node.js y Hardhat o Foundry para despliegue y pruebas.

Acceso a un oráculo de Chainlink en la red utilizada.

🧾 Licencia

Este proyecto está bajo la licencia MIT.
Consulta el archivo LICENSE
 para más detalles.
