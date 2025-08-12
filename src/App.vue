<script setup>
import Header from "./components/header.vue";
import Balance from "./components/Balance.vue";
import IncomeExpense from "./components/IncomeExpense.vue";
import TransactionList from "./components/TransactionList.vue";
import AddTransaction from "./components/AddTransaction.vue";
import { ref, computed, onMounted } from "vue";
import { useToast } from "vue-toastification";

const toast = useToast();

const transactions = ref([]);
onMounted(() => {
  const savedTransactions = JSON.parse(localStorage.getItem("transactions"));
  if (savedTransactions) {
    transactions.value = savedTransactions;
  }
});

//get total
const total = computed(() => {
  return transactions.value.reduce((acc, transaction) => {
    return acc + transaction.amount;
  }, 0);
});

// get income
const income = computed(() => {
  return transactions.value.reduce((acc, transaction) => {
    return transaction.amount > 0 ? acc + transaction.amount : acc;
  }, 0);
});

// get expense
const expense = computed(() => {
  return transactions.value.reduce((acc, transaction) => {
    return transaction.amount < 0 ? acc + transaction.amount : acc;
  }, 0);
});

//handleSubmit
const handleSubmit = (transaction) => {
  transactions.value.push({
    id: generateUniqueID(),
    amount: transaction.amount,
    text: transaction.text,
  });

  savedTransactions();
  toast.success("Transaction added successfully");
};

//generate unique id
const generateUniqueID = () => {
  return Math.floor(Math.random() * 1000000000);
};

//delete transaction
const handleDelete = (id) => {
  transactions.value = transactions.value.filter(
    (transaction) => transaction.id !== id
  );
  savedTransactions();
  toast.error("Transaction removed successfully");
};

//save to local storage

const savedTransactions = () => {
  localStorage.setItem("transactions", JSON.stringify(transactions.value));
};
</script>

<template>
  <Header />
  <div class="container">
    <Balance :total="+total" />
    <IncomeExpense :income="+income" :expense="+expense" />
    <TransactionList
      :transactions="transactions"
      @deleteTransaction="handleDelete"
    />
    <AddTransaction @transactionSubmit="handleSubmit" />
  </div>
</template>
