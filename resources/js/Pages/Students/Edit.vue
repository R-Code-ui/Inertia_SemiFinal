<script setup>
import { useForm, Link } from '@inertiajs/vue3'

const props = defineProps({
  student: Object,
})

const form = useForm({
  student_no: props.student.student_no,
  first_name: props.student.first_name,
  last_name: props.student.last_name,
  email: props.student.email,
})

const submit = () => {
  form.put(route('students.update', props.student.id), {
    preserveScroll: true,
  })
}
</script>

<template>
  <div class="min-h-screen bg-slate-50">
    <div class="mx-auto max-w-2xl px-4 py-10 sm:px-6 lg:px-8">

      <!-- Header -->
      <div class="flex items-start justify-between gap-4">
        <div>
          <h2 class="text-2xl font-semibold text-slate-900">Edit Student</h2>
          <p class="mt-1 text-sm text-slate-600">
            Update the student record information.
          </p>
        </div>

        <Link
          :href="route('students.index')"
          class="inline-flex items-center justify-center rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm font-medium text-slate-700 shadow-sm transition hover:bg-slate-50"
        >
          ← Back
        </Link>
      </div>

      <!-- Form Card -->
      <div class="mt-6 rounded-2xl border border-slate-200 bg-white p-6 shadow-sm">
        <form @submit.prevent="submit" class="space-y-5">

          <!-- Student Number -->
          <div>
            <label class="block text-sm font-medium text-slate-700">
              Student Number
            </label>
            <input
              v-model="form.student_no"
              type="text"
              class="mt-2 w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:border-emerald-500 focus:ring-2 focus:ring-emerald-200"
            />
            <p v-if="form.errors.student_no" class="mt-2 text-sm text-red-600">
              {{ form.errors.student_no }}
            </p>
          </div>

          <!-- First + Last Name -->
          <div class="grid grid-cols-1 gap-4 sm:grid-cols-2">
            <div>
              <label class="block text-sm font-medium text-slate-700">
                First Name
              </label>
              <input
                v-model="form.first_name"
                type="text"
                class="mt-2 w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:border-emerald-500 focus:ring-2 focus:ring-emerald-200"
              />
              <p v-if="form.errors.first_name" class="mt-2 text-sm text-red-600">
                {{ form.errors.first_name }}
              </p>
            </div>

            <div>
              <label class="block text-sm font-medium text-slate-700">
                Last Name
              </label>
              <input
                v-model="form.last_name"
                type="text"
                class="mt-2 w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:border-emerald-500 focus:ring-2 focus:ring-emerald-200"
              />
              <p v-if="form.errors.last_name" class="mt-2 text-sm text-red-600">
                {{ form.errors.last_name }}
              </p>
            </div>
          </div>

          <!-- Email -->
          <div>
            <label class="block text-sm font-medium text-slate-700">
              Email
            </label>
            <input
              v-model="form.email"
              type="email"
              class="mt-2 w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:border-emerald-500 focus:ring-2 focus:ring-emerald-200"
            />
            <p v-if="form.errors.email" class="mt-2 text-sm text-red-600">
              {{ form.errors.email }}
            </p>
          </div>

          <!-- Actions -->
          <div class="flex flex-col gap-3 sm:flex-row sm:items-center">
            <button
              type="submit"
              :disabled="form.processing"
              class="inline-flex items-center justify-center rounded-lg bg-emerald-600 px-4 py-2 text-sm font-medium text-white hover:bg-emerald-700 disabled:opacity-60"
            >
              {{ form.processing ? 'Updating…' : 'Update Student' }}
            </button>

            <button
              type="button"
              @click="form.reset()"
              class="inline-flex items-center justify-center rounded-lg border border-slate-300 bg-white px-4 py-2 text-sm font-medium text-slate-700 hover:bg-slate-50"
            >
              Reset
            </button>
          </div>

        </form>
      </div>
    </div>
  </div>
</template>
