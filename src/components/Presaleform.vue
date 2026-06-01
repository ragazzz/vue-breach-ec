<script setup lang="ts">
import { reactive, ref } from 'vue'

// ——— Tipos ———
interface FormData {
  nombre: string
  apellidos: string
  email: string
  celular: string
  ciudad: string
  autoriza: boolean
}

interface FormErrors {
  nombre?: string
  apellidos?: string
  email?: string
  celular?: string
  ciudad?: string
  autoriza?: string
}

// ——— Datos estáticos ———
const perks = [
  { title: '48h de Anticipación',  desc: 'Acceso a tickets 48 horas antes del público general' },
  { title: 'Mejores Ubicaciones',  desc: 'Elige entre el mejor inventario disponible'          },
  { title: 'Código Exclusivo',     desc: 'Recibirás un código único directamente en tu correo' },
]

// ——— Estado ———
const EMPTY: FormData = {
  nombre: '', apellidos: '', email: '', celular: '', ciudad: '', autoriza: false,
}

const form      = reactive<FormData>({ ...EMPTY })
const errors    = reactive<FormErrors>({})
const submitted = ref(false)

// ——— Helpers ———
function clearError(field: keyof FormErrors) {
  delete errors[field]
}

function inputClass(field: keyof FormErrors) {
  const base = 'w-full bg-black text-white text-sm px-4 py-3 focus:outline-none transition-colors placeholder:text-white/20'
  return errors[field]
    ? `${base} border border-red-500/70 focus:border-red-500`
    : `${base} border border-white/8 focus:border-red-600`
}

// ——— Validación ———
function validate(): boolean {
  // Limpiar errores previos
  Object.keys(errors).forEach((k) => delete errors[k as keyof FormErrors])

  if (!form.nombre.trim())
    errors.nombre = 'El nombre es requerido'
  else if (form.nombre.trim().length < 2)
    errors.nombre = 'Mínimo 2 caracteres'

  if (!form.apellidos.trim())
    errors.apellidos = 'Los apellidos son requeridos'
  else if (form.apellidos.trim().length < 2)
    errors.apellidos = 'Mínimo 2 caracteres'

  if (!form.email.trim())
    errors.email = 'El email es requerido'
  else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email))
    errors.email = 'Ingresa un email válido'

  if (!form.celular.trim())
    errors.celular = 'El celular es requerido'
  else if (!/^\+?[\d\s\-]{7,15}$/.test(form.celular))
    errors.celular = 'Ingresa un número válido (ej: 0991234567)'

  if (!form.ciudad)
    errors.ciudad = 'Selecciona una ciudad'

  if (!form.autoriza)
    errors.autoriza = 'Debes autorizar para continuar'

  return Object.keys(errors).length === 0
}

// ——— Submit ———
function handleSubmit() {
  if (!validate()) return
  console.log('Formulario enviado:', { ...form })
  submitted.value = true
}

function reset() {
  Object.assign(form, EMPTY)
  Object.keys(errors).forEach((k) => delete errors[k as keyof FormErrors])
  submitted.value = false
}
</script>

<template>
  <section id="tickets" class="py-24 px-6 bg-black">

    <!-- ——— Estado de éxito ——— -->
    <div
      v-if="submitted"
      class="max-w-5xl mx-auto flex flex-col items-center text-center gap-6"
    >
      <div class="w-16 h-16 border-2 border-red-600 flex items-center justify-center text-2xl">
        ✓
      </div>
      <h2 class="text-4xl font-heading">¡Listo, {{ form.nombre }}!</h2>
      <p class="text-sm text-white/40 max-w-md leading-relaxed">
        Te enviamos un correo a
        <span class="text-white/70">{{ form.email }}</span>
        con todos los detalles. Cuando abra la preventa para
        <span class="text-red-500">{{ form.ciudad.split('—')[0].trim() }}</span>,
        serás el primero en saberlo.
      </p>
      <button
        @click="reset"
        class="text-xs uppercase tracking-[3px] text-white/30 hover:text-white/60 transition-colors mt-2"
      >
        ← Registrar otra persona
      </button>
    </div>

    <!-- ——— Formulario ——— -->
    <div v-else class="max-w-5xl mx-auto grid md:grid-cols-2 gap-16 items-start">

      <!-- Columna izquierda — info -->
      <div>
        <p class="text-xs uppercase tracking-[6px] text-red-500 mb-3">
          Preventa Oficial
        </p>
        <h2 class="text-5xl font-heading leading-tight mb-6">
          Acceso<br />Anticipado
        </h2>
        <p class="text-sm text-white/40 leading-relaxed mb-10">
          Regístrate para recibir acceso a la preventa antes que el público general
          y asegurar los mejores lugares en cualquiera de las tres ciudades.
        </p>

        <div class="flex flex-col gap-6">
          <div v-for="perk in perks" :key="perk.title" class="flex gap-4 items-start">
            <div>
              <p class="text-sm text-white">{{ perk.title }}</p>
              <p class="text-xs text-white/40 mt-1 leading-relaxed">{{ perk.desc }}</p>
            </div>
          </div>
        </div>
      </div>

      <!-- Columna derecha — formulario -->
      <div class="bg-neutral-900 border border-red-500/15 p-8 md:p-10">
        <p class="text-xs uppercase tracking-[4px] text-white/50 mb-8">
          Registrarme
        </p>

        <form @submit.prevent="handleSubmit" novalidate class="space-y-5">

          <!-- Nombre + Apellidos -->
          <div class="grid grid-cols-2 gap-4">
            <div>
              <label class="block mb-2 text-[10px] uppercase tracking-[3px] text-white/30">
                Nombre
              </label>
              <input
                v-model="form.nombre"
                type="text"
                placeholder="Tyler"
                :class="inputClass('nombre')"
                @input="clearError('nombre')"
              />
              <p v-if="errors.nombre" class="text-[10px] text-red-500 mt-1.5">
                {{ errors.nombre }}
              </p>
            </div>

            <div>
              <label class="block mb-2 text-[10px] uppercase tracking-[3px] text-white/30">
                Apellidos
              </label>
              <input
                v-model="form.apellidos"
                type="text"
                placeholder="Joseph"
                :class="inputClass('apellidos')"
                @input="clearError('apellidos')"
              />
              <p v-if="errors.apellidos" class="text-[10px] text-red-500 mt-1.5">
                {{ errors.apellidos }}
              </p>
            </div>
          </div>

          <!-- Email -->
          <div>
            <label class="block mb-2 text-[10px] uppercase tracking-[3px] text-white/30">
              Email
            </label>
            <input
              v-model="form.email"
              type="email"
              placeholder="you@example.com"
              :class="inputClass('email')"
              @input="clearError('email')"
            />
            <p v-if="errors.email" class="text-[10px] text-red-500 mt-1.5">
              {{ errors.email }}
            </p>
          </div>

          <!-- Celular -->
          <div>
            <label class="block mb-2 text-[10px] uppercase tracking-[3px] text-white/30">
              Celular
            </label>
            <input
              v-model="form.celular"
              type="tel"
              placeholder="0991234567"
              :class="inputClass('celular')"
              @input="clearError('celular')"
            />
            <p v-if="errors.celular" class="text-[10px] text-red-500 mt-1.5">
              {{ errors.celular }}
            </p>
          </div>

          <!-- Ciudad -->
          <div>
            <label class="block mb-2 text-[10px] uppercase tracking-[3px] text-white/30">
              Ciudad
            </label>
            <select
              v-model="form.ciudad"
              :class="inputClass('ciudad')"
              @change="clearError('ciudad')"
            >
              <option value="">Selecciona tu ciudad</option>
              <option value="Quito — 12 Octubre">Quito — 12 Octubre</option>
              <option value="Guayaquil — 16 Octubre">Guayaquil — 16 Octubre</option>
              <option value="Cuenca — 19 Octubre">Cuenca — 19 Octubre</option>
            </select>
            <p v-if="errors.ciudad" class="text-[10px] text-red-500 mt-1.5">
              {{ errors.ciudad }}
            </p>
          </div>

          <!-- Checkbox autorización -->
          <div class="pt-1">
            <label class="flex items-start gap-3 cursor-pointer group" @click="clearError('autoriza')">
              <!-- Input nativo oculto (accesibilidad) -->
              <input
                v-model="form.autoriza"
                type="checkbox"
                class="sr-only"
              />
              <!-- Checkbox visual custom -->
              <div
                class="relative mt-0.5 shrink-0 w-4 h-4 border transition-colors flex items-center justify-center"
                :class="
                  form.autoriza
                    ? 'bg-red-600 border-red-600'
                    : errors.autoriza
                    ? 'border-red-500/70 bg-transparent'
                    : 'border-white/20 bg-transparent group-hover:border-white/40'
                "
              >
                <svg
                  v-if="form.autoriza"
                  class="w-2.5 h-2.5 text-black"
                  viewBox="0 0 10 8"
                  fill="none"
                >
                  <path
                    d="M1 4l3 3 5-6"
                    stroke="currentColor"
                    stroke-width="1.5"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                </svg>
              </div>
              <span class="text-xs text-white/40 leading-relaxed">
                Autorizo recibir correos electrónicos con información sobre las fechas
                de preventa y novedades del Breach World Tour Ecuador 2026.
              </span>
            </label>
            <p v-if="errors.autoriza" class="text-[10px] text-red-500 mt-2 ml-7">
              {{ errors.autoriza }}
            </p>
          </div>

          <!-- Submit -->
          <button
            type="submit"
            class="w-full cursor-pointer bg-red-600 hover:bg-red-700 transition-colors text-black text-xs uppercase tracking-[4px] py-4 mt-2"
          >
            Quiero Acceso a Preventa
          </button>

          <p class="text-[10px] text-white/20 text-center tracking-wide">
            Sin spam. Puedes cancelar tu suscripción en cualquier momento.
          </p>

        </form>
      </div>
    </div>

  </section>
</template>