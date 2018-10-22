Here's the smart contract information of Raffle game.
This contract was deployed on Ropsten testnet https://ropsten.infura.io/

**1. Contract owner:** <br/>
0x48b2F0F0b403B29667E7a54775451873d927185a

**2. Contract owner:** <br/>
0xd15157BB4F2C7282aDce352baD9A8e72CaF0294B

**3. Contract address:** <br/>
0x19D68a512c39dc89A0028160c781913968c190EC

**4. Contract ABI code:**<br/>
[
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
      "inputs": [
        {
          "name": "",
          "type": "uint256"
        }
      ],
      "name": "potTokenAmts",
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
          "type": "address"
        }
      ],
      "name": "gameTokenStatuses",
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
      "inputs": [],
      "name": "isActiveTokenPayment",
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
          "type": "address"
        },
        {
          "name": "",
          "type": "uint256"
        }
      ],
      "name": "gameWinnerIndexes",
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
      "constant": false,
      "inputs": [],
      "name": "unpause",
      "outputs": [],
      "payable": false,
      "stateMutability": "nonpayable",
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
      "name": "potTokens",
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
      "inputs": [
        {
          "name": "",
          "type": "address"
        }
      ],
      "name": "potPlayerIndexes",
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
      "name": "paused",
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
      "constant": false,
      "inputs": [],
      "name": "renounceOwnership",
      "outputs": [],
      "payable": false,
      "stateMutability": "nonpayable",
      "type": "function"
    },
    {
      "constant": true,
      "inputs": [],
      "name": "lengthOfPotTokens",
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
      "name": "gameWinners",
      "outputs": [
        {
          "name": "player_",
          "type": "address"
        },
        {
          "name": "totalOwnedTickets_",
          "type": "uint256"
        },
        {
          "name": "totalUsedWeiAmt_",
          "type": "uint256"
        },
        {
          "name": "potPrizeWeiAmt_",
          "type": "uint256"
        },
        {
          "name": "potEndedTimeStamp_",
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
      "name": "lengthOfGameWinners",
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
      "constant": false,
      "inputs": [],
      "name": "pause",
      "outputs": [],
      "payable": false,
      "stateMutability": "nonpayable",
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
      "name": "tokenFeeRate",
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
    },
    {
      "constant": true,
      "inputs": [
        {
          "name": "",
          "type": "uint256"
        }
      ],
      "name": "potPlayers",
      "outputs": [
        {
          "name": "player_",
          "type": "address"
        },
        {
          "name": "totalOwnedTickets_",
          "type": "uint256"
        },
        {
          "name": "totalUsedWeiAmt_",
          "type": "uint256"
        },
        {
          "name": "potPrizeWeiAmt_",
          "type": "uint256"
        },
        {
          "name": "potEndedTimeStamp_",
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
      "inputs": [],
      "name": "weiFeeRate",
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
      "inputs": [
        {
          "name": "",
          "type": "uint256"
        }
      ],
      "name": "gameTokens",
      "outputs": [
        {
          "name": "contract_",
          "type": "address"
        },
        {
          "name": "symbol_",
          "type": "bytes32"
        },
        {
          "name": "decimals_",
          "type": "uint256"
        },
        {
          "name": "amountPerTicket_",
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
      "name": "lengthOfGameTokens",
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
          "type": "address"
        }
      ],
      "name": "potTokenIndexes",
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
          "type": "address"
        }
      ],
      "name": "gameTokenIndexes",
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
      "constant": false,
      "inputs": [
        {
          "name": "_newOwner",
          "type": "address"
        }
      ],
      "name": "transferOwnership",
      "outputs": [],
      "payable": false,
      "stateMutability": "nonpayable",
      "type": "function"
    },
    {
      "constant": true,
      "inputs": [],
      "name": "lengthOfPotPlayers",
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
      "inputs": [
        {
          "name": "_operatorAddress",
          "type": "address"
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
          "name": "_weiFeeRate",
          "type": "uint256"
        },
        {
          "name": "_tokenFeeRate",
          "type": "uint256"
        }
      ],
      "payable": false,
      "stateMutability": "nonpayable",
      "type": "constructor"
    },
    {
      "payable": true,
      "stateMutability": "payable",
      "type": "fallback"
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
          "indexed": true,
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
      "name": "PurchaseTicketsByWei",
      "type": "event"
    },
    {
      "anonymous": false,
      "inputs": [
        {
          "indexed": true,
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
          "name": "potEndedTimestamp",
          "type": "uint256"
        }
      ],
      "name": "DrawTicketSuccessful",
      "type": "event"
    },
    {
      "anonymous": false,
      "inputs": [
        {
          "indexed": true,
          "name": "winnerAddress",
          "type": "address"
        }
      ],
      "name": "DrawTicketFailed",
      "type": "event"
    },
    {
      "anonymous": false,
      "inputs": [
        {
          "indexed": true,
          "name": "from_",
          "type": "address"
        },
        {
          "indexed": true,
          "name": "to_",
          "type": "address"
        },
        {
          "indexed": true,
          "name": "token_",
          "type": "address"
        },
        {
          "indexed": false,
          "name": "tokenAmount_",
          "type": "uint256"
        }
      ],
      "name": "TokenTransferFailed",
      "type": "event"
    },
    {
      "anonymous": false,
      "inputs": [
        {
          "indexed": true,
          "name": "from_",
          "type": "address"
        },
        {
          "indexed": true,
          "name": "to_",
          "type": "address"
        },
        {
          "indexed": true,
          "name": "token_",
          "type": "address"
        },
        {
          "indexed": false,
          "name": "tokenAmount_",
          "type": "uint256"
        }
      ],
      "name": "TokenTransferSuccessful",
      "type": "event"
    },
    {
      "anonymous": false,
      "inputs": [],
      "name": "Pause",
      "type": "event"
    },
    {
      "anonymous": false,
      "inputs": [],
      "name": "Unpause",
      "type": "event"
    },
    {
      "anonymous": false,
      "inputs": [
        {
          "indexed": true,
          "name": "previousOwner",
          "type": "address"
        }
      ],
      "name": "OwnershipRenounced",
      "type": "event"
    },
    {
      "anonymous": false,
      "inputs": [
        {
          "indexed": true,
          "name": "previousOwner",
          "type": "address"
        },
        {
          "indexed": true,
          "name": "newOwner",
          "type": "address"
        }
      ],
      "name": "OwnershipTransferred",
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
      "outputs": [],
      "payable": false,
      "stateMutability": "nonpayable",
      "type": "function"
    },
    {
      "constant": false,
      "inputs": [
        {
          "name": "_isActiveTokenPayment",
          "type": "bool"
        }
      ],
      "name": "setTokenPaymentStatus",
      "outputs": [],
      "payable": false,
      "stateMutability": "nonpayable",
      "type": "function"
    },
    {
      "constant": false,
      "inputs": [
        {
          "name": "_tokens",
          "type": "address[]"
        },
        {
          "name": "_tokenSymbols",
          "type": "bytes32[]"
        },
        {
          "name": "_tokenDecimals",
          "type": "uint256[]"
        },
        {
          "name": "_amountPerTicket",
          "type": "uint256[]"
        }
      ],
      "name": "addNewTokenPaymentInfo",
      "outputs": [],
      "payable": false,
      "stateMutability": "nonpayable",
      "type": "function"
    },
    {
      "constant": false,
      "inputs": [
        {
          "name": "_tokens",
          "type": "address[]"
        }
      ],
      "name": "removeTokenPaymentInfo",
      "outputs": [],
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
          "name": "_weiFeeRate",
          "type": "uint256"
        },
        {
          "name": "_tokenFeeRate",
          "type": "uint256"
        }
      ],
      "name": "setTicketSales",
      "outputs": [],
      "payable": false,
      "stateMutability": "nonpayable",
      "type": "function"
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
      "inputs": [],
      "name": "deactivateGame",
      "outputs": [],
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
      "name": "openPot",
      "outputs": [],
      "payable": false,
      "stateMutability": "nonpayable",
      "type": "function"
    },
    {
      "constant": false,
      "inputs": [
        {
          "name": "_potClosedTimestamp",
          "type": "uint256"
        }
      ],
      "name": "closePot",
      "outputs": [],
      "payable": false,
      "stateMutability": "nonpayable",
      "type": "function"
    },
    {
      "constant": false,
      "inputs": [
        {
          "name": "_tokens",
          "type": "address[]"
        },
        {
          "name": "_tokenAmts",
          "type": "uint256[]"
        }
      ],
      "name": "purchaseTicketsByTokens",
      "outputs": [],
      "payable": false,
      "stateMutability": "nonpayable",
      "type": "function"
    },
    {
      "constant": false,
      "inputs": [],
      "name": "purchaseTicketsByWei",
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
      "name": "prepareOpeningNextPot",
      "outputs": [],
      "payable": false,
      "stateMutability": "nonpayable",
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
          "type": "uint256[1000]"
        }
      ],
      "payable": false,
      "stateMutability": "view",
      "type": "function"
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
      "name": "getRaffleParams",
      "outputs": [
        {
          "name": "",
          "type": "uint256"
        },
        {
          "name": "",
          "type": "uint256"
        },
        {
          "name": "",
          "type": "uint256"
        },
        {
          "name": "",
          "type": "uint256"
        },
        {
          "name": "",
          "type": "uint256"
        },
        {
          "name": "",
          "type": "uint256"
        },
        {
          "name": "",
          "type": "uint256"
        },
        {
          "name": "",
          "type": "uint256"
        },
        {
          "name": "",
          "type": "uint256"
        },
        {
          "name": "",
          "type": "uint256"
        },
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
          "name": "_from",
          "type": "uint256"
        },
        {
          "name": "_noPlayers",
          "type": "uint256"
        }
      ],
      "name": "get100PotPlayers",
      "outputs": [
        {
          "components": [
            {
              "name": "player_",
              "type": "address"
            },
            {
              "name": "totalOwnedTickets_",
              "type": "uint256"
            },
            {
              "name": "totalUsedWeiAmt_",
              "type": "uint256"
            },
            {
              "name": "usedTokens_",
              "type": "address[]"
            },
            {
              "name": "totalUsedTokenAmts_",
              "type": "uint256[]"
            },
            {
              "name": "ticketStartNumbers_",
              "type": "uint256[]"
            },
            {
              "name": "ticketEndNumbers_",
              "type": "uint256[]"
            },
            {
              "name": "potPrizeWeiAmt_",
              "type": "uint256"
            },
            {
              "name": "potPrizeTokens_",
              "type": "address[]"
            },
            {
              "name": "potPrizeTokenAmts_",
              "type": "uint256[]"
            },
            {
              "name": "potEndedTimeStamp_",
              "type": "uint256"
            }
          ],
          "name": "",
          "type": "tuple[100]"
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
          "name": "_player",
          "type": "address"
        }
      ],
      "name": "getPotPlayerInfoByAddress",
      "outputs": [
        {
          "components": [
            {
              "name": "player_",
              "type": "address"
            },
            {
              "name": "totalOwnedTickets_",
              "type": "uint256"
            },
            {
              "name": "totalUsedWeiAmt_",
              "type": "uint256"
            },
            {
              "name": "usedTokens_",
              "type": "address[]"
            },
            {
              "name": "totalUsedTokenAmts_",
              "type": "uint256[]"
            },
            {
              "name": "ticketStartNumbers_",
              "type": "uint256[]"
            },
            {
              "name": "ticketEndNumbers_",
              "type": "uint256[]"
            },
            {
              "name": "potPrizeWeiAmt_",
              "type": "uint256"
            },
            {
              "name": "potPrizeTokens_",
              "type": "address[]"
            },
            {
              "name": "potPrizeTokenAmts_",
              "type": "uint256[]"
            },
            {
              "name": "potEndedTimeStamp_",
              "type": "uint256"
            }
          ],
          "name": "",
          "type": "tuple"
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
          "name": "_player",
          "type": "address"
        }
      ],
      "name": "getPotPlayerTotalOwnedTicketsAndUsedWeiByAddress",
      "outputs": [
        {
          "name": "",
          "type": "uint256"
        },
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
          "name": "_player",
          "type": "address"
        }
      ],
      "name": "getPotPlayerUsedTokensByAddress",
      "outputs": [
        {
          "name": "",
          "type": "address[1000]"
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
          "name": "_player",
          "type": "address"
        }
      ],
      "name": "getPotPlayerUsedTokenAmtsByAddress",
      "outputs": [
        {
          "name": "",
          "type": "uint256[1000]"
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
          "name": "_winner",
          "type": "address"
        },
        {
          "name": "_index",
          "type": "uint256"
        }
      ],
      "name": "getUsedTokensByWinnerAddressAndIndex",
      "outputs": [
        {
          "name": "",
          "type": "address[1000]"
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
          "name": "_winner",
          "type": "address"
        },
        {
          "name": "_index",
          "type": "uint256"
        }
      ],
      "name": "getUsedTokenAmtsByWinnerAddressAndIndex",
      "outputs": [
        {
          "name": "",
          "type": "uint256[1000]"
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
          "name": "_winner",
          "type": "address"
        }
      ],
      "name": "getWonTimeByAddress",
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
      "name": "getActiveGameTokens",
      "outputs": [
        {
          "components": [
            {
              "name": "contract_",
              "type": "address"
            },
            {
              "name": "symbol_",
              "type": "bytes32"
            },
            {
              "name": "decimals_",
              "type": "uint256"
            },
            {
              "name": "amountPerTicket_",
              "type": "uint256"
            }
          ],
          "name": "",
          "type": "tuple[100]"
        }
      ],
      "payable": false,
      "stateMutability": "view",
      "type": "function"
    },
    {
      "constant": true,
      "inputs": [],
      "name": "getPotStatus",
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