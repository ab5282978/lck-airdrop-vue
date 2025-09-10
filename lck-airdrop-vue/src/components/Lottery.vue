<template>
  <div>
    <button @click="connectWallet">
      {{ currentAccount ? '已连接: ' + shortAddress(currentAccount) : '连接钱包' }}
    </button>

    <div v-if="currentAccount">
      <p>你的地址: {{ currentAccount }}</p>
      <p>授权状态: {{ allowance }} LCK</p>

      <button @click="approveLCK">授权 LCK 给奖池合约</button>
      <button @click="buyNFT">购买 NFT</button>
      
      <h2>我的NFTs</h2>
      <ul>
        <li v-for="id in myNFTs" :key="id">NFT ID: {{ id }}</li>
      </ul>

      <hr />

      <!-- 新增：显示当前期号 -->
      <h2>当前彩票期号: {{ currentRound }}</h2>

      <!-- 查询当期中奖号码 -->
      <h3>当期中奖号码</h3>
      <button @click="loadCurrentWinners">查询当期中奖号码</button>
      <ul>
        <li v-for="(w, idx) in currentWinners" :key="idx">中奖NFT: {{ w }}</li>
      </ul>

      <!-- 查询往期 -->
      <h3>查询往期中奖号码</h3>
      <input v-model="queryRound" type="number" placeholder="输入期号" />
      <button @click="loadRoundWinners">查询</button>
      <ul>
        <li v-for="(w, idx) in queryWinners" :key="idx">中奖NFT: {{ w }}</li>
      </ul>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { ethers } from 'ethers'
import LCKCoinABI from '../contracts/LCKCoin.json'
import LotteryNFTABI from '../contracts/LotteryNFT.json'
import LotteryPoolABI from '../contracts/LotteryPool.json'

// 部署地址
const LCKCoinAddress = "0x8A791620dd6260079BF849Dc5567aDC3F2FdC318"
const LotteryNFTAddress = "0x610178dA211FEF7D417bC0e6FeD39F05609AD788"
const LotteryPoolAddress = "0xB7f8BC63BbcaD18155201308C8f3540b07f84F5e"

const currentAccount = ref(null)
const allowance = ref("0")
const myNFTs = ref([])
const currentRound = ref(0)
const currentWinners = ref([])
const queryRound = ref(0)
const queryWinners = ref([])

let provider, signer, lckContract, nftContract, poolContract

function shortAddress(addr) {
  return addr.slice(0, 6) + "..." + addr.slice(-4)
}

async function connectWallet() {
  if (!window.ethereum) {
    alert("请安装 MetaMask")
    return
  }
  provider = new ethers.providers.Web3Provider(window.ethereum)
  await provider.send("eth_requestAccounts", [])
  signer = provider.getSigner()
  currentAccount.value = await signer.getAddress()

  lckContract = new ethers.Contract(LCKCoinAddress, LCKCoinABI, signer)
  nftContract = new ethers.Contract(LotteryNFTAddress, LotteryNFTABI, signer)
  poolContract = new ethers.Contract(LotteryPoolAddress, LotteryPoolABI, signer)

  await checkAllowance()
  await loadMyNFTs()
  await loadCurrentRound()
}

async function checkAllowance() {
  const result = await lckContract.allowance(currentAccount.value, LotteryPoolAddress)
  allowance.value = ethers.utils.formatUnits(result, 18)
}

async function approveLCK() {
  const tx = await lckContract.approve(LotteryPoolAddress, ethers.utils.parseUnits("1000000", 18))
  await tx.wait()
  await checkAllowance()
}

async function buyNFT() {
  const tx = await poolContract.buyNFT()
  await tx.wait()
  await loadMyNFTs()
}

async function loadMyNFTs() {
  myNFTs.value = []
  const balance = await nftContract.balanceOf(currentAccount.value)
  for (let i = 0; i < balance; i++) {
    const tokenId = await nftContract.tokenOfOwnerByIndex(currentAccount.value, i)
    myNFTs.value.push(tokenId.toString())
  }
}

async function loadCurrentRound() {
  currentRound.value = (await poolContract.currentRound()).toNumber()
  queryRound.value = currentRound.value
}

async function loadCurrentWinners() {
  try {
    const result = await poolContract.getWinners(currentRound.value)
    currentWinners.value = result.map(r => r.toString())
  } catch (err) {
    console.error("查询当前中奖号码失败", err)
    alert("还没有开奖")
  }
}

async function loadRoundWinners() {
  try {
    const result = await poolContract.getWinners(queryRound.value)
    queryWinners.value = result.map(r => r.toString())
  } catch (err) {
    console.error("查询往期中奖号码失败", err)
    alert("该期还没有开奖")
  }
}
</script>
