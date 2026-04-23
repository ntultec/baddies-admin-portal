<template>
  <Dialog
    v-model:visible="dialogVisible"
    header="Add New Escort"
    :style="{ width: '90vw', maxWidth: '1200px' }"
    :modal="true"
    :closable="!saving"
    :closeOnEscape="!saving"
    class="add-escort-dialog"
  >
    <div class="dialog-content">
      <div class="form-container">
        <form @submit.prevent="saveEscort">
          <!-- Basic Information Section -->
          <div class="form-section">
            <h3>Basic Information</h3>
            <div class="form-grid">
              <div class="field">
                <label>Stage Name <span class="required">*</span></label>
                <InputText 
                  v-model="form.stageName" 
                  required
                  :disabled="saving"
                  placeholder="e.g., Jessica"
                />
              </div>
              
              <div class="field">
                <label>Age <span class="required">*</span></label>
                <InputNumber 
                  v-model="form.age" 
                  :min="18" 
                  :max="99"
                  required
                  :disabled="saving"
                  placeholder="25"
                />
              </div>
              
              <div class="field">
                <label>Phone Number <span class="required">*</span></label>
                <InputText 
                  v-model="form.phoneNumber" 
                  required
                  :disabled="saving"
                  placeholder="+1 234 567 8900"
                />
              </div>
              
              <div class="field">
                <label>Location <span class="required">*</span></label>
                <InputText 
                  v-model="form.location" 
                  required
                  :disabled="saving"
                  placeholder="City, State"
                />
              </div>
            </div>
          </div>

          <!-- Physical Attributes Section -->
          <div class="form-section">
            <h3>Physical Attributes</h3>
            <div class="form-grid">
              <div class="field">
                <label>Nationality</label>
                <InputText v-model="form.nationality" :disabled="saving" />
              </div>
              
              <div class="field">
                <label>Height</label>
                <InputText v-model="form.height" :disabled="saving" placeholder="e.g., 170cm" />
              </div>
              
              <div class="field">
                <label>Weight</label>
                <InputText v-model="form.weight" :disabled="saving" placeholder="e.g., 55kg" />
              </div>
              
              <div class="field">
                <label>Body Type</label>
                <Dropdown 
                  v-model="form.bodyType" 
                  :options="bodyTypes" 
                  placeholder="Select body type"
                  :disabled="saving"
                  class="w-full"
                />
              </div>
              
              <div class="field">
                <label>Hair Color</label>
                <Dropdown 
                  v-model="form.hairColor" 
                  :options="hairColors" 
                  placeholder="Select hair color"
                  :disabled="saving"
                  class="w-full"
                />
              </div>
              
              <div class="field">
                <label>Eye Color</label>
                <Dropdown 
                  v-model="form.eyeColor" 
                  :options="eyeColors" 
                  placeholder="Select eye color"
                  :disabled="saving"
                  class="w-full"
                />
              </div>
              
              <div class="field">
                <label>Ethnicity</label>
                <Dropdown 
                  v-model="form.ethnicity" 
                  :options="ethnicities" 
                  placeholder="Select ethnicity"
                  :disabled="saving"
                  class="w-full"
                />
              </div>
              
              <div class="field">
                <label>Measurements</label>
                <InputText v-model="form.measurements" :disabled="saving" placeholder="e.g., 34-24-36" />
              </div>
              
              <div class="field">
                <label>Bust</label>
                <InputText v-model="form.bust" :disabled="saving" placeholder="34" />
              </div>
              
              <div class="field">
                <label>Waist</label>
                <InputText v-model="form.waist" :disabled="saving" placeholder="24" />
              </div>
              
              <div class="field">
                <label>Hips</label>
                <InputText v-model="form.hips" :disabled="saving" placeholder="36" />
              </div>
            </div>
          </div>

          <!-- Lifestyle Section -->
          <div class="form-section">
            <h3>Lifestyle</h3>
            <div class="checkbox-group">
              <div class="checkbox-item">
                <Checkbox v-model="form.smoking" :binary="true" :disabled="saving" inputId="smoking" />
                <label for="smoking">Smoking</label>
              </div>
              <div class="checkbox-item">
                <Checkbox v-model="form.drinking" :binary="true" :disabled="saving" inputId="drinking" />
                <label for="drinking">Drinking</label>
              </div>
              <div class="checkbox-item">
                <Checkbox v-model="form.tattoos" :binary="true" :disabled="saving" inputId="tattoos" />
                <label for="tattoos">Tattoos</label>
              </div>
              <div class="checkbox-item">
                <Checkbox v-model="form.piercings" :binary="true" :disabled="saving" inputId="piercings" />
                <label for="piercings">Piercings</label>
              </div>
            </div>
          </div>

          <!-- Languages & Services Section -->
          <div class="form-section">
            <h3>Languages & Services</h3>
            <div class="form-grid">
              <div class="field">
                <label>Languages</label>
                <MultiSelect 
                  v-model="form.languages" 
                  :options="languages" 
                  placeholder="Select languages"
                  display="chip"
                  :disabled="saving"
                  class="w-full"
                />
              </div>
              
              <div class="field">
                <label>Services Offered</label>
                <MultiSelect 
                  v-model="form.services" 
                  :options="services" 
                  placeholder="Select services"
                  display="chip"
                  :disabled="saving"
                  class="w-full"
                />
              </div>
              
              <div class="field md:col-span-2">
                <label>Availability Times</label>
                <InputText 
                  v-model="form.availabilityTimes" 
                  :disabled="saving"
                  placeholder="e.g., Mon-Fri 6pm-12am, Weekends 24/7"
                  class="w-full"
                />
              </div>
            </div>
          </div>

          <!-- Rates Section -->
          <div class="form-section">
            <h3>Rates & Travel</h3>
            <div class="form-grid">
              <div class="field">
                <label>Hourly Rate ($) <span class="required">*</span></label>
                <InputNumber 
                  v-model="form.pricePerHour" 
                  :min="0" 
                  mode="currency" 
                  currency="USD"
                  required
                  :disabled="saving"
                  class="w-full"
                />
              </div>
              
              <div class="field">
                <label>Incall Rate ($)</label>
                <InputNumber 
                  v-model="form.incallRate" 
                  :min="0" 
                  mode="currency" 
                  currency="USD"
                  :disabled="saving"
                  class="w-full"
                />
              </div>
              
              <div class="field">
                <label>Outcall Rate ($)</label>
                <InputNumber 
                  v-model="form.outcallRate" 
                  :min="0" 
                  mode="currency" 
                  currency="USD"
                  :disabled="saving"
                  class="w-full"
                />
              </div>
              
              <div class="field">
                <label>Travel Radius (km)</label>
                <InputNumber 
                  v-model="form.travelRadius" 
                  :min="0"
                  :disabled="saving"
                  class="w-full"
                />
              </div>
              
              <div class="field">
                <label>Travel Fee ($)</label>
                <InputNumber 
                  v-model="form.travelFee" 
                  :min="0" 
                  mode="currency" 
                  currency="USD"
                  :disabled="saving"
                  class="w-full"
                />
              </div>
            </div>
          </div>

          <!-- Bio Section -->
          <div class="form-section">
            <h3>Bio & Description</h3>
            <div class="field">
              <label>Bio <span class="required">*</span></label>
              <Textarea 
                v-model="form.bio" 
                rows="6" 
                required
                :disabled="saving"
                placeholder="Describe the escort's personality, interests, and what clients can expect..."
                class="w-full"
              />
            </div>
          </div>

          <!-- Image Upload Section -->
          <div class="form-section">
            <h3>Images</h3>
            <div class="upload-section">
              <FileUpload
                ref="fileUpload"
                name="files"
                :multiple="true"
                accept="image/*"
                :maxFileSize="10485760"
                :disabled="saving || uploadingImages"
                @select="onFilesSelected"
                @remove="onFileRemoved"
                @clear="clearFiles"
                :showUploadButton="false"
                class="file-upload"
              >
                <template #empty>
                  <div class="upload-placeholder">
                    <i class="pi pi-cloud-upload" style="font-size: 3rem"></i>
                    <p>Drag and drop images here or click to browse</p>
                    <small>Supported formats: JPG, PNG, GIF, WebP (Max 10MB each)</small>
                  </div>
                </template>
              </FileUpload>

              <!-- Upload Progress -->
              <div v-if="uploadingImages" class="upload-progress">
                <ProgressSpinner style="width: 50px; height: 50px" />
                <p>Uploading images... {{ uploadProgress }}%</p>
              </div>

              <!-- Uploaded Images Preview -->
              <div v-if="uploadedImages.length > 0" class="uploaded-images">
                <h4>Uploaded Images ({{ uploadedImages.length }})</h4>
                <div class="images-grid">
                  <div 
                    v-for="(img, index) in uploadedImages" 
                    :key="index"
                    class="uploaded-image-card"
                    :class="{ 'profile-card': img.isProfile }"
                  >
                    <img :src="img.url" :alt="`Upload ${index + 1}`" />
                    <div class="image-overlay">
                      <Button 
                        v-if="!img.isProfile"
                        icon="pi pi-star" 
                        severity="info"
                        text
                        rounded
                        size="small"
                        @click="setAsProfile(index)"
                        title="Set as Profile Image"
                      />
                      <Button 
                        icon="pi pi-times" 
                        severity="danger"
                        text
                        rounded
                        size="small"
                        @click="removeImage(index)"
                        title="Remove"
                      />
                    </div>
                    <div v-if="img.isProfile" class="profile-badge">
                      <i class="pi pi-check-circle"></i> Profile
                    </div>
                  </div>
                </div>
              </div>

              <!-- Image Guidelines -->
              <div class="image-guidelines">
                <small>
                  <i class="pi pi-info-circle"></i>
                  The first image will be automatically set as the profile image. You can change this later.
                </small>
              </div>
            </div>
          </div>

          <!-- Form Actions -->
          <div class="form-actions">
            <Button 
              type="button" 
              label="Cancel" 
              severity="secondary" 
              outlined
              :disabled="saving"
              @click="closeDialog"
            />
            <Button 
              type="submit" 
              label="Create Escort" 
              icon="pi pi-save"
              :loading="saving"
              :disabled="saving || !isFormValid"
            />
          </div>
        </form>
      </div>
    </div>
  </Dialog>
</template>

<script setup>
import { ref, reactive, computed, watch } from 'vue'
import { useToast } from 'primevue/usetoast'
import Dialog from 'primevue/dialog'
import InputText from 'primevue/inputtext'
import InputNumber from 'primevue/inputnumber'
import Textarea from 'primevue/textarea'
import Dropdown from 'primevue/dropdown'
import MultiSelect from 'primevue/multiselect'
import Checkbox from 'primevue/checkbox'
import Button from 'primevue/button'
import FileUpload from 'primevue/fileupload'
import ProgressSpinner from 'primevue/progressspinner'
import api from '@/services/api'

const props = defineProps({
  visible: {
    type: Boolean,
    required: true
  }
})

const emit = defineEmits(['update:visible', 'escort-created'])

const toast = useToast()
const fileUpload = ref(null)

// Form state
const form = reactive({
  // Basic info
  stageName: '',
  age: null,
  phoneNumber: '',
  bio: '',
  location: '',
  pricePerHour: 0,
  available: true,
  
  // Physical attributes
  nationality: '',
  height: '',
  weight: '',
  bust: '',
  waist: '',
  hips: '',
  hairColor: '',
  eyeColor: '',
  ethnicity: '',
  measurements: '',
  bodyType: '',
  
  // Lifestyle
  smoking: false,
  drinking: false,
  tattoos: false,
  piercings: false,
  
  // Services
  languages: [],
  services: [],
  availabilityTimes: '',
  
  // Rates
  incallRate: null,
  outcallRate: null,
  travelRadius: null,
  travelFee: null
})

// UI state
const saving = ref(false)
const uploadingImages = ref(false)
const uploadProgress = ref(0)
const uploadedImages = ref([])
const filesToUpload = ref([])

// Options arrays
const bodyTypes = ref([])
const hairColors = ref([])
const eyeColors = ref([])
const ethnicities = ref([])
const languages = ref([])
const services = ref([])

// Dialog visibility
const dialogVisible = computed({
  get: () => props.visible,
  set: (val) => emit('update:visible', val)
})

// Form validation
const isFormValid = computed(() => {
  return form.stageName?.trim() &&
         form.age &&
         form.age >= 18 &&
         form.phoneNumber?.trim() &&
         form.location?.trim() &&
         form.pricePerHour > 0 &&
         form.bio?.trim()
})

// Load dropdown options
const loadOptions = async () => {
  try {
    const [bodyRes, hairRes, eyeRes, ethnicityRes, langRes, serviceRes] = await Promise.all([
      api.get('/api/admin/escorts/options/body-types'),
      api.get('/api/admin/escorts/options/hair-colors'),
      api.get('/api/admin/escorts/options/eye-colors'),
      api.get('/api/admin/escorts/options/ethnicities'),
      api.get('/api/admin/escorts/options/languages'),
      api.get('/api/admin/escorts/options/services')
    ])

    bodyTypes.value = bodyRes.data || []
    hairColors.value = hairRes.data || []
    eyeColors.value = eyeRes.data || []
    ethnicities.value = ethnicityRes.data || []
    languages.value = langRes.data || []
    services.value = serviceRes.data || []
  } catch (error) {
    console.error('Error loading options:', error)
  }
}

// Handle file selection
const onFilesSelected = (event) => {
  const files = Array.from(event.files)
  filesToUpload.value = [...filesToUpload.value, ...files]
  
  // Preview images
  files.forEach(file => {
    const reader = new FileReader()
    reader.onload = (e) => {
      uploadedImages.value.push({
        url: e.target.result,
        file: file,
        isProfile: uploadedImages.value.length === 0 // First image is profile by default
      })
    }
    reader.readAsDataURL(file)
  })
}

// Handle file removal
const onFileRemoved = (event) => {
  const removedFile = event.file
  const index = filesToUpload.value.findIndex(f => f.name === removedFile.name)
  if (index !== -1) {
    filesToUpload.value.splice(index, 1)
    uploadedImages.value.splice(index, 1)
  }
}

// Clear all files
const clearFiles = () => {
  filesToUpload.value = []
  uploadedImages.value = []
}

// Set image as profile
const setAsProfile = (index) => {
  uploadedImages.value.forEach((img, i) => {
    img.isProfile = i === index
  })
}

// Remove image
const removeImage = (index) => {
  uploadedImages.value.splice(index, 1)
  filesToUpload.value.splice(index, 1)
  
  // If we removed the profile image and there are other images, set the first as profile
  if (uploadedImages.value.length > 0 && !uploadedImages.value.some(img => img.isProfile)) {
    uploadedImages.value[0].isProfile = true
  }
}

// Upload images to server
const uploadImages = async (escortId) => {
  if (filesToUpload.value.length === 0) return []
  
  uploadingImages.value = true
  uploadProgress.value = 0
  
  const uploadedUrls = []
  const total = filesToUpload.value.length
  
  for (let i = 0; i < total; i++) {
    const file = filesToUpload.value[i]
    const formData = new FormData()
    formData.append('file', file)
    
    try {
      const response = await api.post(
        `/api/admin/images/escort/${escortId}`,
        formData,
        {
          headers: { 'Content-Type': 'multipart/form-data' },
          onUploadProgress: (progressEvent) => {
            const percentCompleted = Math.round(
              ((i + (progressEvent.loaded / progressEvent.total)) / total) * 100
            )
            uploadProgress.value = percentCompleted
          }
        }
      )
      
      uploadedUrls.push({
        url: response.data.url,
        isProfile: uploadedImages.value[i]?.isProfile || false
      })
    } catch (error) {
      console.error('Error uploading image:', error)
      toast.add({
        severity: 'error',
        summary: 'Upload Failed',
        detail: `Failed to upload ${file.name}`,
        life: 3000
      })
    }
  }
  
  uploadingImages.value = false
  uploadProgress.value = 0
  return uploadedUrls
}

// Save escort
// Save escort - Replace your existing saveEscort function with this
const saveEscort = async () => {
  if (!isFormValid.value) {
    toast.add({
      severity: 'warn',
      summary: 'Validation Error',
      detail: 'Please fill in all required fields',
      life: 3000
    })
    return
  }
  
  saving.value = true
  
  try {
    // Create payload matching your C# CreateEscortDto
    const payload = {
      stageName: form.stageName,
      age: Number(form.age),
      phoneNumber: form.phoneNumber,
      bio: form.bio,
      location: form.location,
      pricePerHour: Number(form.pricePerHour),
      available: true,
      active: true,
      verified: false,
      nationality: form.nationality || null,
      height: form.height || null,
      weight: form.weight || null,
      bust: form.bust || null,
      waist: form.waist || null,
      hips: form.hips || null,
      hairColor: form.hairColor || null,
      eyeColor: form.eyeColor || null,
      ethnicity: form.ethnicity || null,
      languages: form.languages || [],
      services: form.services || [],
      measurements: form.measurements || null,
      bodyType: form.bodyType || null,
      smoking: form.smoking,
      drinking: form.drinking,
      tattoos: form.tattoos,
      piercings: form.piercings,
      availabilityTimes: form.availabilityTimes || null,
      incallRate: form.incallRate ? Number(form.incallRate) : null,
      outcallRate: form.outcallRate ? Number(form.outcallRate) : null,
      travelRadius: form.travelRadius ? Number(form.travelRadius) : null,
      travelFee: form.travelFee ? Number(form.travelFee) : null
    }
    
    // Log the exact payload being sent
    console.log('📤 Sending payload:', JSON.stringify(payload, null, 2))
    
    const response = await api.post('/api/admin/escorts', payload)
    console.log('✅ Success:', response.data)
    
    const escortId = response.data?.id || response.data?.escortId
    
    if (!escortId) {
      throw new Error('Escort ID not returned from server')
    }
    
    // Upload images if any
    if (filesToUpload.value.length > 0) {
      const uploadedUrls = await uploadImages(escortId)
      const profileImage = uploadedUrls.find(img => img.isProfile)
      if (profileImage) {
        await api.patch(`/api/admin/escorts/${escortId}/profile-image`, {
          imageUrl: profileImage.url
        })
      }
    }
    
    toast.add({
      severity: 'success',
      summary: 'Success',
      detail: 'Escort created successfully',
      life: 3000
    })
    
    resetForm()
    emit('escort-created')
    closeDialog()
    
  } catch (error) {
    console.error('Error creating escort:', error)
    
    // Log the full error details
    if (error.response) {
      console.error('❌ Error response status:', error.response.status)
      console.error('❌ Error response data:', error.response.data)
      console.error('❌ Error response headers:', error.response.headers)
      
      // Try to extract meaningful error message
      let errorMessage = 'Failed to create escort'
      
      if (typeof error.response.data === 'string') {
        errorMessage = error.response.data
      } else if (error.response.data?.message) {
        errorMessage = error.response.data.message
      } else if (error.response.data?.title) {
        errorMessage = error.response.data.title
      } else if (error.response.data?.errors) {
        const errors = Object.values(error.response.data.errors).flat()
        errorMessage = errors.join(', ')
      } else if (error.response.data?.detail) {
        errorMessage = error.response.data.detail
      }
      
      toast.add({
        severity: 'error',
        summary: 'Creation Failed',
        detail: errorMessage,
        life: 7000
      })
    } else if (error.request) {
      console.error('❌ No response received:', error.request)
      toast.add({
        severity: 'error',
        summary: 'Network Error',
        detail: 'No response from server',
        life: 5000
      })
    } else {
      console.error('❌ Error:', error.message)
      toast.add({
        severity: 'error',
        summary: 'Error',
        detail: error.message,
        life: 5000
      })
    }
  } finally {
    saving.value = false
  }
}


// Reset form
const resetForm = () => {
  Object.keys(form).forEach(key => {
    if (Array.isArray(form[key])) {
      form[key] = []
    } else if (typeof form[key] === 'boolean') {
      form[key] = false
    } else if (typeof form[key] === 'number') {
      form[key] = null
    } else {
      form[key] = ''
    }
  })
  form.pricePerHour = 0
  form.available = true
  
  clearFiles()
}

// Close dialog
const closeDialog = () => {
  if (!saving.value) {
    resetForm()
    dialogVisible.value = false
  }
}

// Watch for dialog open to load options
watch(() => props.visible, (isVisible) => {
  if (isVisible) {
    loadOptions()
  }
})
</script>

<style scoped>
.add-escort-dialog {
  max-height: 90vh;
}

.dialog-content {
  max-height: calc(90vh - 120px);
  overflow-y: auto;
  padding: 1rem 0;
}

.form-container {
  padding: 0 1rem;
}

.form-section {
  border-bottom: 1px solid #e5e7eb;
  padding-bottom: 1.5rem;
  margin-bottom: 1.5rem;
}

.form-section:last-child {
  border-bottom: none;
  margin-bottom: 0;
  padding-bottom: 0;
}

.form-section h3 {
  margin: 0 0 1rem 0;
  color: #1f2937;
  font-size: 1.1rem;
  font-weight: 600;
}

.form-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1rem;
}

.field {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.field label {
  font-weight: 500;
  color: #374151;
  font-size: 0.875rem;
}

.required {
  color: #ef4444;
}

.checkbox-group {
  display: flex;
  gap: 2rem;
  flex-wrap: wrap;
}

.checkbox-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

/* Upload Section */
.upload-section {
  margin-top: 1rem;
}

.upload-placeholder {
  text-align: center;
  padding: 2rem;
  border: 2px dashed #d1d5db;
  border-radius: 8px;
  background: #f9fafb;
}

.upload-placeholder i {
  color: #9ca3af;
  margin-bottom: 0.5rem;
}

.upload-placeholder p {
  margin: 0.5rem 0;
  color: #6b7280;
}

.upload-placeholder small {
  color: #9ca3af;
}

.upload-progress {
  text-align: center;
  padding: 1rem;
}

.uploaded-images {
  margin-top: 1rem;
}

.uploaded-images h4 {
  margin: 0 0 0.75rem 0;
  font-size: 0.95rem;
  color: #374151;
}

.images-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
  gap: 1rem;
}

.uploaded-image-card {
  position: relative;
  border-radius: 8px;
  overflow: hidden;
  border: 2px solid #e5e7eb;
  transition: transform 0.2s;
}

.uploaded-image-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.uploaded-image-card.profile-card {
  border-color: #3b82f6;
}

.uploaded-image-card img {
  width: 100%;
  height: 120px;
  object-fit: cover;
}

.image-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 0.5rem;
  opacity: 0;
  transition: opacity 0.2s;
}

.uploaded-image-card:hover .image-overlay {
  opacity: 1;
}

.profile-badge {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  background: rgba(59, 130, 246, 0.9);
  color: white;
  font-size: 0.7rem;
  padding: 0.25rem;
  text-align: center;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.25rem;
}

.image-guidelines {
  margin-top: 1rem;
  padding: 0.75rem;
  background: #f0f9ff;
  border-radius: 6px;
  color: #0369a1;
}

/* Form Actions */
.form-actions {
  display: flex;
  justify-content: flex-end;
  gap: 0.75rem;
  margin-top: 1.5rem;
  padding-top: 1rem;
  border-top: 1px solid #e5e7eb;
}

/* Utility Classes */
.w-full {
  width: 100%;
}

.md\:col-span-2 {
  grid-column: span 2;
}

/* Responsive */
@media (max-width: 768px) {
  .form-grid {
    grid-template-columns: 1fr;
  }
  
  .md\:col-span-2 {
    grid-column: span 1;
  }
  
  .images-grid {
    grid-template-columns: repeat(auto-fill, minmax(100px, 1fr));
  }
}

/* PrimeVue overrides */
:deep(.p-fileupload) {
  border: none;
}

:deep(.p-fileupload-content) {
  padding: 0;
}

:deep(.p-dialog-content) {
  padding: 0 1.5rem 1.5rem;
}
</style>