# TUTORIAL 2: PREPARE UI TEMPLATE

## STEP 1
- Create folder **layouts**
- Create file **_default.vue_** in folder **layouts**
- Copy and paste the following code in **_default.vue_**
```
<template>
<div>
    <b-navbar toggleable="lg" type="dark" variant="primary">
        <b-navbar-brand href="#">NavBar</b-navbar-brand>

        <b-navbar-toggle target="nav-collapse"></b-navbar-toggle>

        <b-collapse id="nav-collapse" is-nav>
            <b-navbar-nav>
                <b-nav-item to="/">Home</b-nav-item>
                <b-nav-item to="/employee">Employee</b-nav-item>
            </b-navbar-nav>
        </b-collapse>
    </b-navbar>

    <Nuxt />
</div>
</template>
```

## STEP 2
- Create folder **pages**
- Create file **_index.vue_** in folder **pages**
- Copy and paste the following code in **_index.vue_**
```
<template>
<div>
    <h1>HOME PAGE</h1>
</div>
</template>
```

## STEP 3
- Create folder **employee** in folder **pages**
- Create file **_index.vue_** in folder **employee**
- Copy and paste the following code in **_index.vue_**
```
<template>
<div>
    <b-container>
        <b-row>
            <b-col cols="12">
                <b-card>
                    <b-button to="/employee/create" class="mb-1">New Employee</b-button>
                    <b-table :items="items" :fields="fields">
                        <template #cell(action)="data">
                            <b-link to="">Edit</b-link>
                            <b-link @click="remove(data.item.id)">Remove</b-link>
                        </template>
                    </b-table>
                </b-card>
            </b-col>
        </b-row>
    </b-container>
</div>
</template>
```

## STEP 4
- Copy and paste the following code below `</template>`
```
<script>
export default {
    data() {
        return {
            items: [],
            fields: []
        }
    },
}
</script>
```

## STEP 5
- Copy and paste the following code below `data(){...}`
```
mounted() {
    this.getData()
},

methods: {
    // READ DATA
    async getData() {
        try {
            let response = await this.$axios.$get(``)
        } catch (error) {
            console.error(error)
        } finally {}
    },

    // DELETE DATA
    async remove(id) {
        try {
            await this.$axios.$delete(``)
        } catch (error) {
            console.error(error)
        } finally {}
    },
}
```

## STEP 6
- Save and run
```
npm run dev
```

#
[<< Prev](https://code.cloud-connect.asia/ajmalnorshawali/crud-in-multiple-pages/-/blob/master/Tutorial%201:%20Install%20Nuxt.md)
|
[Next >>](https://code.cloud-connect.asia/ajmalnorshawali/crud-in-multiple-pages/-/blob/master/Tutorial%203:%20Create%20Data.md)
