<template>
  <div class="container">
    <h2>LCK 空投领取测试</h2>

    <div class="form-group">
      <label>领取金额 (LCK):</label>
      <input type="text" v-model="amount" />
    </div>

    <div class="form-group">
      <label>Proof (JSON 数组):</label>
      <textarea rows="5" v-model="proof"></textarea>
    </div>

    <button @click="claimAirdrop">Claim</button>

    <div class="status">{{ status }}</div>
  </div>
</template>

<script setup>
import { ref } from "vue";
import { ethers } from "ethers";
import LCKAirdropAbi from "./LCKAirdropAbi.json"; // 你的合约 ABI

const AIRDROP_ADDRESS = "0xe7f1725E7734CE288F8367e1Bb143E90bb3F0512"; // 填写部署好的合约地址

const amount = ref("");
const proof = ref("");
const status = ref("");

async function claimAirdrop() {
  try {
    if (!window.ethereum) {
      alert("请安装 MetaMask");
      return;
    }

    const provider = new ethers.providers.Web3Provider(window.ethereum);
    await provider.send("eth_requestAccounts", []);
    const signer = provider.getSigner();

    const contract = new ethers.Contract(AIRDROP_ADDRESS, LCKAirdropAbi, signer);

    // 解析 proof JSON
    let proofArray;
    try {
      proofArray = JSON.parse(proof.value);
    } catch {
      alert("Proof 请输入有效的 JSON 数组");
      return;
    }

    const tx = await contract.claim(ethers.utils.parseEther(amount.value), proofArray);
    status.value = "交易发送中...";
    await tx.wait();
    status.value = "领取成功！";
  } catch (err) {
    console.error(err);
    status.value = "领取失败: " + (err?.data?.message || err.message);
  }
}
</script>

<style scoped>
.container {
  padding: 2rem;
  font-family: Arial, sans-serif;
}

.form-group {
  margin-bottom: 1rem;
}

textarea {
  width: 100%;
}

.status {
  margin-top: 1rem;
  font-weight: bold;
}
</style>
