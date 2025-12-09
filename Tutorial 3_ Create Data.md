# TUTORIAL 3: CREATE DATA

## STEP 1
- Create file **_create.vue_** in folder **employee**
- Copy and paste the following code in **_create.vue_**
```
<template>
<div>
    <b-container>
        <b-row>
            <b-col cols="12">
                <b-card>
                    <b-form>
                        <b-form-group label="Name">
                            <b-form-input v-model="createForm.employeeName"></b-form-input>
                        </b-form-group>
                        <b-form-group label="Email">
                            <b-form-input v-model="createForm.employeeEmail"></b-form-input>
                        </b-form-group>
                        <b-form-group label="Contact No">
                            <b-form-input v-model="createForm.employeeContactNo"></b-form-input>
                        </b-form-group>
                        <b-form-group label="Date of Birth">
                            <b-form-datepicker v-model="createForm.employeeDOB"></b-form-datepicker>
                        </b-form-group>
                    </b-form>

                    <b-button to="/people" variant="light">Cancel</b-button>
                    <b-button @click="save()" variant="primary">Save</b-button>
                </b-card>
            </b-col>
        </b-row>
    </b-container>
</div>
</template>
```

## STEP 2
- Copy and paste the following code below `</template>`
```
<script>
export default {
    data() {
        return {
            createForm: {
                employeeName: '',
                employeeEmail: '',
                employeeContactNo: 0,
                employeeDOB: '',
            },
        }
    },

    methods: {
        // CREATE DATA
        async save() {
            let formData = {
                employeeName: this.createForm.employeeName,
                employeeEmail: this.createForm.employeeEmail,
                employeeContactNo: this.createForm.employeeContactNo,
                employeeDOB: this.createForm.employeeDOB,
                // ...this.createForm
            }
            try {
                await this.$axios.$post(`https://leave-application.konti.cloud-connect.asia/employees`, formData)
                
                this.$router.push('/employee')
            } catch (error) {
                console.error(error)
            } finally {}
        },
    }
}
</script>
```

## STEP 3
- Save and run
```
npm run dev
```

#
[<< Prev](https://code.cloud-connect.asia/ajmalnorshawali/crud-in-multiple-pages/-/blob/master/Tutorial%202:%20Prepare%20UI%20Template.md)
|
[Next >>](https://code.cloud-connect.asia/ajmalnorshawali/crud-in-multiple-pages/-/blob/master/Tutorial%204:%20Mapping.md)
