# TUTORIAL 4: MAPPING DATA

## STEP 1
- Open file **_index.vue_** in folder **employee**
- Copy the following code and replace the `methods() {...}`
```
methods: {
    // READ DATA
    async getData() {
        try {
            let response = await this.$axios.$get(`https://leave-application.konti.cloud-connect.asia/employees`)
            console.log('getData', response)

            this.items = response
        } catch (error) {
            console.error(error)
        } finally {}
    },

    // DELETE DATA
    async remove(id) {
        try {
            await this.$axios.$delete(`https://leave-application.konti.cloud-connect.asia/employees/${id}`)
            await this.getData()
        } catch (error) {
            console.error(error)
        } finally {}
    },
}
```

## STEP 2
- Copy the following code and replace the `data() {...}`
```
data() {
    return {
        items: [],
        fields: [
            'employeeName',
            'employeeEmail',
            'employeeContactNo',
            'employeeContactNo',
            'employeeDOB',
            'action',
        ]
    }
},
```

## STEP 3
- Save and run 
```
npm run dev
```

#
[<< Prev](https://code.cloud-connect.asia/ajmalnorshawali/crud-in-multiple-pages/-/blob/master/Tutorial%203:%20Create%20Data.md)
|
[Next >>](https://code.cloud-connect.asia/ajmalnorshawali/crud-in-multiple-pages/-/blob/master/Tutorial%205:%20Edit%20Data.md)
