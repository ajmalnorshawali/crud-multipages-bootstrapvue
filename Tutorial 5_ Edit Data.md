# TUTORIAL 5: EDIT DATA

## STEP 1
- Open file **_index.vue_** in folder **employee**
- Copy the following code and replace the `<b-link to="">Edit</b-link>`
```
<b-link :to="`employee/${data.item.id}`">Edit</b-link>
```

## STEP 2
- Create file **__id.vue_** in folder **employee**
- Copy and paste the following code in **__id.vue_**
```
<template>
<div>
    <b-container>
        <b-row>
            <b-col cols="12">
                <b-card>
                    <b-form>
                        <b-form-group label="Name">
                            <b-form-input v-model="editForm.employeeName"></b-form-input>
                        </b-form-group>
                        <b-form-group label="Email">
                            <b-form-input v-model="editForm.employeeEmail"></b-form-input>
                        </b-form-group>
                        <b-form-group label="Contact No">
                            <b-form-input v-model="editForm.employeeContactNo"></b-form-input>
                        </b-form-group>
                        <b-form-group label="Date of Birth">
                            <b-form-datepicker v-model="editForm.employeeDOB"></b-form-datepicker>
                        </b-form-group>
                    </b-form>

                    <b-button to="/employee" variant="light">Cancel</b-button>
                    <b-button @click="update()" variant="primary">Update</b-button>
                </b-card>
            </b-col>
        </b-row>
    </b-container>
</div>
</template>
```

## STEP 3
- Copy and paste the following code below `</template>`
```
<script>
export default {
    data() {
        return {
            editForm: {
                employeeName: '',
                employeeEmail: '',
                employeeContactNo: 0,
                employeeDOB: '',
            },
            dataId: null,
        }
    },

    mounted() {
        this.getDataById()
    },

    methods: {
        // READ DATA
        async getDataById() {
            try {
                let response = await this.$axios.$get(`https://leave-application.konti.cloud-connect.asia/employees/${this.$route.params.id}`)
                console.log('getDataById', response)

                this.dataId = response.id
                this.editForm.employeeName = response.employeeName
                this.editForm.employeeEmail = response.employeeEmail
                this.editForm.employeeContactNo = response.employeeContactNo
                this.editForm.employeeDOB = response.employeeDOB
            } catch (error) {
                console.error(error)
            } finally {}
        },

        // UPDATE DATA
        async update() {
            let formData = {
                employeeName: this.editForm.employeeName,
                employeeEmail: this.editForm.employeeEmail,
                employeeContactNo: this.editForm.employeeContactNo,
                employeeDOB: this.editForm.employeeDOB,
                // ...this.editForm
            }

            try {
                await this.$axios.$put(`https://leave-application.konti.cloud-connect.asia/employees/${this.dataId}`, formData)
                
                this.$router.push('/employee')
            } catch (error) {
                console.error(error)
            } finally {}
        },
    }
}
</script>
```

## STEP 4
- Save and run
```
npm run dev
```

#
[<< Prev](https://code.cloud-connect.asia/ajmalnorshawali/crud-in-multiple-pages/-/blob/master/Tutorial%204:%20Mapping.md)
