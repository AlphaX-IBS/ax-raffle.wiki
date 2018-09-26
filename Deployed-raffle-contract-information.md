Here's the smart contract information of Raffle game.
This contract was deployed on Ropsten testnet https://ropsten.infura.io/

**1. Contract owner:** <br/>
0x6De037bf6D5B933285711232330B933deafB16F5

**2. Contract address:** <br/>
0xC3Df8Fa863fdCEDAC0DbF4E2de05DE4AA3629bE7

**3. Contract ABI code:**<br/>
[
	{
		"anonymous": false,
		"inputs": [
			{
				"indexed": false,
				"name": "winnerAddress",
				"type": "address"
			},
			{
				"indexed": false,
				"name": "winnerTicketNumber",
				"type": "uint256"
			},
			{
				"indexed": false,
				"name": "winnerPrize",
				"type": "uint256"
			},
			{
				"indexed": false,
				"name": "potEndedTimestamp",
				"type": "uint256"
			}
		],
		"name": "DrawTicket",
		"type": "event"
	},
	{
		"constant": false,
		"inputs": [],
		"name": "activateGame",
		"outputs": [],
		"payable": false,
		"stateMutability": "nonpayable",
		"type": "function"
	},
	{
		"constant": false,
		"inputs": [
			{
				"name": "_newOwnerAddr",
				"type": "address"
			}
		],
		"name": "changeOwner",
		"outputs": [],
		"payable": false,
		"stateMutability": "nonpayable",
		"type": "function"
	},
	{
		"constant": false,
		"inputs": [],
		"name": "deactivateGame",
		"outputs": [],
		"payable": false,
		"stateMutability": "nonpayable",
		"type": "function"
	},
	{
		"constant": false,
		"inputs": [],
		"name": "drawTicket",
		"outputs": [],
		"payable": false,
		"stateMutability": "nonpayable",
		"type": "function"
	},
	{
		"constant": false,
		"inputs": [],
		"name": "LCGRandom",
		"outputs": [
			{
				"name": "",
				"type": "uint256"
			}
		],
		"payable": false,
		"stateMutability": "nonpayable",
		"type": "function"
	},
	{
		"constant": false,
		"inputs": [],
		"name": "prepareOpeningNextPot",
		"outputs": [],
		"payable": false,
		"stateMutability": "nonpayable",
		"type": "function"
	},
	{
		"anonymous": false,
		"inputs": [
			{
				"indexed": false,
				"name": "_deactive",
				"type": "bool"
			}
		],
		"name": "DeactivateGame",
		"type": "event"
	},
	{
		"anonymous": false,
		"inputs": [
			{
				"indexed": false,
				"name": "playerAddress",
				"type": "address"
			},
			{
				"indexed": false,
				"name": "weiAmount",
				"type": "uint256"
			},
			{
				"indexed": false,
				"name": "startTicketNumber",
				"type": "uint256"
			},
			{
				"indexed": false,
				"name": "endTicketNumber",
				"type": "uint256"
			}
		],
		"name": "PurchaseTicketsByEther",
		"type": "event"
	},
	{
		"constant": false,
		"inputs": [],
		"name": "purchaseTicketsByEther",
		"outputs": [],
		"payable": true,
		"stateMutability": "payable",
		"type": "function"
	},
	{
		"anonymous": false,
		"inputs": [
			{
				"indexed": false,
				"name": "_active",
				"type": "bool"
			}
		],
		"name": "ActivateGame",
		"type": "event"
	},
	{
		"constant": false,
		"inputs": [
			{
				"name": "_operatorAddress",
				"type": "address"
			}
		],
		"name": "setOperatorWalletAddress",
		"outputs": [
			{
				"name": "",
				"type": "bool"
			}
		],
		"payable": false,
		"stateMutability": "nonpayable",
		"type": "function"
	},
	{
		"constant": false,
		"inputs": [
			{
				"name": "_potOpenedTimestamp",
				"type": "uint256"
			},
			{
				"name": "_potSellingPeriod",
				"type": "uint256"
			},
			{
				"name": "_potOpeningPeriod",
				"type": "uint256"
			}
		],
		"name": "setPotOpenParams",
		"outputs": [
			{
				"name": "",
				"type": "bool"
			}
		],
		"payable": false,
		"stateMutability": "nonpayable",
		"type": "function"
	},
	{
		"constant": false,
		"inputs": [
			{
				"name": "_weiPerTicket",
				"type": "uint256"
			},
			{
				"name": "_feeRate",
				"type": "uint256"
			}
		],
		"name": "setPotSaleParams",
		"outputs": [
			{
				"name": "",
				"type": "bool"
			}
		],
		"payable": false,
		"stateMutability": "nonpayable",
		"type": "function"
	},
	{
		"constant": false,
		"inputs": [],
		"name": "ticketNumberRandom",
		"outputs": [
			{
				"name": "",
				"type": "uint256"
			}
		],
		"payable": false,
		"stateMutability": "nonpayable",
		"type": "function"
	},
	{
		"inputs": [
			{
				"name": "_operatorAddress",
				"type": "address"
			},
			{
				"name": "_pot1stOpenedTimestamp",
				"type": "uint256"
			},
			{
				"name": "_potSellingPeriod",
				"type": "uint256"
			},
			{
				"name": "_potOpeningPeriod",
				"type": "uint256"
			},
			{
				"name": "_weiPerTicket",
				"type": "uint256"
			},
			{
				"name": "_feeRate",
				"type": "uint256"
			}
		],
		"payable": false,
		"stateMutability": "nonpayable",
		"type": "constructor"
	},
	{
		"constant": true,
		"inputs": [],
		"name": "checkCurrentTimestamp",
		"outputs": [
			{
				"name": "",
				"type": "uint256"
			}
		],
		"payable": false,
		"stateMutability": "view",
		"type": "function"
	},
	{
		"constant": true,
		"inputs": [],
		"name": "feeRate",
		"outputs": [
			{
				"name": "",
				"type": "uint256"
			}
		],
		"payable": false,
		"stateMutability": "view",
		"type": "function"
	},
	{
		"constant": true,
		"inputs": [],
		"name": "gameIsActive",
		"outputs": [
			{
				"name": "",
				"type": "bool"
			}
		],
		"payable": false,
		"stateMutability": "view",
		"type": "function"
	},
	{
		"constant": true,
		"inputs": [
			{
				"name": "",
				"type": "uint256"
			}
		],
		"name": "gameWinnerList",
		"outputs": [
			{
				"name": "winnerAddress",
				"type": "address"
			},
			{
				"name": "totalWei",
				"type": "uint256"
			},
			{
				"name": "potEndedTimestamp",
				"type": "uint256"
			}
		],
		"payable": false,
		"stateMutability": "view",
		"type": "function"
	},
	{
		"constant": true,
		"inputs": [
			{
				"name": "_ticketNumber",
				"type": "uint256"
			}
		],
		"name": "lookUpPlayerAddressByTicketNumber",
		"outputs": [
			{
				"name": "",
				"type": "address"
			}
		],
		"payable": false,
		"stateMutability": "view",
		"type": "function"
	},
	{
		"constant": true,
		"inputs": [
			{
				"name": "_playerAddress",
				"type": "address"
			}
		],
		"name": "lookUpTicketNumbersByPlayerAddress",
		"outputs": [
			{
				"name": "",
				"type": "uint256[]"
			}
		],
		"payable": false,
		"stateMutability": "view",
		"type": "function"
	},
	{
		"constant": true,
		"inputs": [],
		"name": "operatorAddress",
		"outputs": [
			{
				"name": "",
				"type": "address"
			}
		],
		"payable": false,
		"stateMutability": "view",
		"type": "function"
	},
	{
		"constant": true,
		"inputs": [],
		"name": "owner",
		"outputs": [
			{
				"name": "",
				"type": "address"
			}
		],
		"payable": false,
		"stateMutability": "view",
		"type": "function"
	},
	{
		"constant": true,
		"inputs": [],
		"name": "potClosedTimestamp",
		"outputs": [
			{
				"name": "",
				"type": "uint256"
			}
		],
		"payable": false,
		"stateMutability": "view",
		"type": "function"
	},
	{
		"constant": true,
		"inputs": [],
		"name": "potEndedTimestamp",
		"outputs": [
			{
				"name": "",
				"type": "uint256"
			}
		],
		"payable": false,
		"stateMutability": "view",
		"type": "function"
	},
	{
		"constant": true,
		"inputs": [],
		"name": "potOpenedTimestamp",
		"outputs": [
			{
				"name": "",
				"type": "uint256"
			}
		],
		"payable": false,
		"stateMutability": "view",
		"type": "function"
	},
	{
		"constant": true,
		"inputs": [],
		"name": "potOpeningPeriod",
		"outputs": [
			{
				"name": "",
				"type": "uint256"
			}
		],
		"payable": false,
		"stateMutability": "view",
		"type": "function"
	},
	{
		"constant": true,
		"inputs": [
			{
				"name": "",
				"type": "uint256"
			}
		],
		"name": "potPlayerList",
		"outputs": [
			{
				"name": "playerAddress",
				"type": "address"
			},
			{
				"name": "ticketStartNumber",
				"type": "uint256"
			},
			{
				"name": "ticketEndNumber",
				"type": "uint256"
			}
		],
		"payable": false,
		"stateMutability": "view",
		"type": "function"
	},
	{
		"constant": true,
		"inputs": [],
		"name": "potSellingPeriod",
		"outputs": [
			{
				"name": "",
				"type": "uint256"
			}
		],
		"payable": false,
		"stateMutability": "view",
		"type": "function"
	},
	{
		"constant": true,
		"inputs": [],
		"name": "ticketNumberCeiling",
		"outputs": [
			{
				"name": "",
				"type": "uint256"
			}
		],
		"payable": false,
		"stateMutability": "view",
		"type": "function"
	},
	{
		"constant": true,
		"inputs": [],
		"name": "totalWeiPot",
		"outputs": [
			{
				"name": "",
				"type": "uint256"
			}
		],
		"payable": false,
		"stateMutability": "view",
		"type": "function"
	},
	{
		"constant": true,
		"inputs": [],
		"name": "weiPerTicket",
		"outputs": [
			{
				"name": "",
				"type": "uint256"
			}
		],
		"payable": false,
		"stateMutability": "view",
		"type": "function"
	}
]