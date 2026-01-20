<script>
import { useExpenseStore } from "@/stores/expenseStore";
import { useLogStore } from "@/stores/logStore";
import { getUserId } from "@/utils/session";
import { mapActions } from "pinia";
import { PlusCircle, AlertCircle, X } from "lucide-vue-next";
import RegisterInput from "@/components/RegisterInput.vue";
import Button from "../Button.vue";
import { toast, confirmAction } from "@/utils/swal";
import { formattedIncome } from "@/utils/utils";

export default {
  name: "CreateExpenseModal",
  components: {
    PlusCircle,
    AlertCircle,
    X,
    RegisterInput,
    Button,
  },
  props: {
    categories: {
      type: Array,
      default: () => [],
    },
    wallets: {
      type: Array,
      default: () => [],
    },
  },
  setup() {
    const expenseStore = useExpenseStore();
    return { expenseStore };
  },
  data() {
    return {
      isOpen: false,

      // Dados do formulário
      date: new Date().toISOString().substr(0, 10),
      name: "",
      amount: "",
      description: "",
      categoryId: "",
      selectedWalletId: null,
      selectedWalletName: null,
      error: null,
      isSubmitted: false,
    };
  },
  computed: {
    nameValid() {
      if (!this.isSubmitted && !this.name) return null;
      return this.name.length > 0;
    },
    amountValid() {
      if (!this.isSubmitted && !this.amount) return null;
      return this.amount > 0;
    },
    dateValid() {
      if (!this.isSubmitted && !this.date) return null;
      return !!this.date;
    },
    categoryClass() {
      const base =
        "w-full bg-[#9e9e9e]/50 rounded-xl px-3 py-2 hover:bg-[#C5C4CB]/50 focus:bg-[#C5C4CB]/50 transition-colors outline-1";

      if (!this.isSubmitted && !this.categoryId)
        return `${base} outline-gray-500`;
      return this.categoryId
        ? `${base} outline-green-500`
        : `${base} outline-red-500`;
    },
    textareaClass() {
      return "w-full bg-[#9e9e9e]/50 rounded-xl px-3 py-2 hover:bg-[#C5C4CB]/50 focus:bg-[#C5C4CB]/50 transition-colors outline-1 outline-gray-500 focus:outline-1 resize-none";
    },
  },
  methods: {
    ...mapActions(useLogStore, ["addNewLog"]),
    getButtonClass(wallet) {
      return this.selectedWalletId == wallet.id
        ? "border-stackrgreen-500"
        : "border-border";
    },

    handleWallet(wallet) {
      if (wallet.id === this.selectedWalletId) {
        this.selectedWalletId = null;
        this.selectedWalletName = null;
      } else {
        this.selectedWalletId = wallet.id;
        this.selectedWalletName = wallet.name;
      }
    },

    openModal() {
      this.isOpen = true;
      this.error = null;
    },

    closeModal() {
      this.isOpen = false;
      this.resetForm();
    },

    resetForm() {
      this.name = "";
      this.amount = "";
      this.description = "";
      this.categoryId = "";
      this.date = new Date().toISOString().substr(0, 10);
      this.isSubmitted = false;
      this.selectedWalletId = null;
      this.selectedWalletName = null;
      this.error = null;
    },

    async createExpense() {
      this.isSubmitted = true;

      if (!this.categoryId || !this.name || !this.amount || !this.date) {
        this.error = "Por favor, preencha todos os campos obrigatórios.";
        return;
      }

      this.error = null;

      try {
        const numericAmount = Number(this.amount);

        await this.expenseStore.addExpense(
          this.date,
          this.name,
          this.categoryId,
          numericAmount,
          this.description,
        );

        await this.addNewLog(
          getUserId(),
          "expense",
          null,
          "add",
          numericAmount,
        );

        if (this.selectedWalletId) {
          this.$emit("withdrawWallet", {
            walletId: this.selectedWalletId,
            amount: -numericAmount,
            walletName: this.selectedWalletName,
          });

          await this.addNewLog(
            getUserId(),
            "wallet",
            this.selectedWalletId,
            "withdraw",
            numericAmount,
          );

          toast.fire({
            title: `Retiraste ${formattedIncome(numericAmount)} da carteira ${
              this.selectedWalletName
            }`,
            icon: "error",
          });
        }

        this.closeModal();

        toast.fire({
          icon: "success",
          title: "Despesa Adicionada!",
        });
      } catch (e) {
        console.error(e);
        this.error = "Ocorreu um erro ao criar a despesa.";
      }
    },
  },
};
</script>

<template>
  <div>
    <Button @click="openModal" variant="fill" class="gap-2">
      <PlusCircle class="w-5 h-5" />
      Adicionar Despesa
    </Button>

    <Transition name="fade">
      <div
        v-if="isOpen"
        class="fixed inset-0 z-50 flex items-center justify-center bg-black/60 backdrop-blur-sm p-4"
        @click.self="closeModal"
      >
        <div
          class="relative w-full max-w-2xl bg-secondary-bg rounded-2xl shadow-2xl border border-border flex flex-col max-h-[90vh] overflow-y-auto"
        >
          <button
            @click="closeModal"
            class="absolute top-4 right-4 p-2 text-secondary-text hover:text-primary-text hover:bg-black/5 rounded-full transition-colors"
          >
            <X class="w-6 h-6" />
          </button>

          <div class="p-8 pb-0 text-center">
            <h2
              class="text-3xl font-extrabold font-ProximaNova text-primary-text"
            >
              Nova Despesa
            </h2>
            <p class="mt-2 text-sm text-secondary-text font-Roboto">
              Preencha os detalhes abaixo.
            </p>
          </div>

          <form @submit.prevent="createExpense" class="p-8 pt-6 space-y-6">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              <RegisterInput
                labelText="Nome da Despesa"
                inputType="text"
                v-model="name"
                :isValid="nameValid"
              />

              <RegisterInput
                labelText="Valor (€)"
                inputType="number"
                v-model="amount"
                :isValid="amountValid"
              />

              <div class="flex flex-col gap-y-1 p-2">
                <label class="ml-1 font-Roboto text-primary-text"
                  >Categoria :</label
                >

                <select v-model="categoryId" :class="categoryClass">
                  <option value="" disabled selected class="text-gray-500">
                    Selecione...
                  </option>
                  <option
                    v-for="cat in categories"
                    :key="cat.id"
                    :value="cat.id"
                  >
                    {{ cat.label }}
                  </option>
                </select>
              </div>

              <RegisterInput
                labelText="Data"
                inputType="date"
                v-model="date"
                :isValid="dateValid"
              />
            </div>

            <div class="flex flex-col gap-y-1 p-2">
              <label class="ml-1 font-Roboto text-primary-text"
                >Descrição (Opcional) :</label
              >
              <textarea
                v-model="description"
                rows="3"
                placeholder="Detalhes adicionais..."
                :class="textareaClass"
              ></textarea>
            </div>
            <div class="flex flex-col gap-y-1 p-2">
              <label class="ml-1 font-Roboto text-primary-text"
                >Retirar de Carteira (Opcional) :</label
              >
              <div
                class="w-full bg-none max-h-50 overflow-auto flex flex-col gap-2"
              >
                <div v-for="wallet in wallets" :key="wallet.id">
                  <button
                    type="button"
                    class="flex w-full border rounded-lg px-3 py-2 bg-navbar-bg"
                    :class="getButtonClass(wallet)"
                    @click.stop="handleWallet(wallet)"
                  >
                    <p>{{ wallet.name }}</p>
                  </button>
                </div>
              </div>
            </div>

            <div
              v-if="error"
              class="flex items-center gap-2 p-3 bg-red-500/10 border border-red-500/20 text-red-500 rounded-lg text-sm font-bold font-ProximaNova mx-2"
            >
              <AlertCircle class="w-4 h-4" />
              <span>{{ error }}</span>
            </div>

            <div class="px-2 pt-2">
              <button
                type="submit"
                class="w-full flex justify-center py-3 px-4 rounded-lg text-stackrblack bg-stackrgreen-500 hover:bg-stackrgreen-200 font-bold font-ProximaNova transition-all shadow-md transform hover:scale-[1.01]"
              >
                <span class="flex items-center gap-2">
                  <PlusCircle class="w-5 h-5" />
                  Registar Despesa
                </span>
              </button>
            </div>
          </form>
        </div>
      </div>
    </Transition>
  </div>
</template>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

:deep(label) {
  font-family: "Roboto", sans-serif;
  color: var(--primary-text);
}
:deep(input) {
  color: #000000;
}
:root[class~="dark"] ::-webkit-calendar-picker-indicator {
  filter: invert(1);
}
</style>
