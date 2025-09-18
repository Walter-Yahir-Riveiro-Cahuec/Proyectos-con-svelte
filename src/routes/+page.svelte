<script lang="ts">
  let products = [
    {
      id: 1,
      name: "MSI Katana B15",
      description: "MSI laptop",
      category: "laptop",
      imageURL: "",
    },
    {
      id: 2,
      name: "Mause Razer",
      description: "Gaming mouse",
      category: "peripherials",
      imageURL: "",
    },
  ];

  let product = {
    id: 0,
    name: "",
    description: "",
    category: "",
    imageURL: "",
  };

  const cleanProduct = () => {
    product = {
      id: 0,
      name: "",
      description: "",
      category: "",
      imageURL: "",
    };
    isEditing = false;
  };

  const onSubmitHandler = (e: SubmitEvent) => {
    e.preventDefault();
    if (isEditing) {
      products = products.map((p) => (p.id === product.id ? product : p));
    } else {
      const newId =
        products.length > 0 ? products[products.length - 1].id + 1 : 1;
      products = [...products, { ...product, id: newId }];
    }
    cleanProduct();
  };

  const onDeleteHandler = (id: number) => {
    products = products.filter((product) => product.id !== id);
  };

  let isEditing = false;

  const onEditHandler = (id: number) => {
    const productToEdit = products.find((p) => p.id === id);

    if (productToEdit) {
      product = productToEdit;
      isEditing = true;
    }
  };
</script>

<main class="bg-gray-100 min-h-screen py-8">
  <div class="container mx-auto px-4">
    <div class="flex flex-col md:flex-row -mx-2">
      <div class="w-full md:w-1/2 px-2">
        {#each products as item}
          <div class="bg-white rounded-lg shadow-md p-4 mb-4 flex">
            <div class="w-1/3 flex items-center justify-center p-2">
              {#if !item.imageURL}
                <img
                  src="/images/not-found.png"
                  alt="No product found"
                  class="w-full h-auto max-h-40 object-contain"
                />
              {:else}
                <img
                  src={item.imageURL}
                  alt={item.name}
                  class="w-full h-auto max-h-40 object-contain"
                />
              {/if}
            </div>
            <div class="w-2/3 pl-4">
              <div class="card-body">
                <h5 class="text-xl font-semibold mb-2">
                  <strong class="mr-2">{item.name}</strong>
                  <span
                    class="bg-blue-200 text-blue-800 text-xs font-medium px-2.5 py-0.5 rounded-full"
                    >{item.category}</span
                  >
                </h5>
                <p class="text-gray-600 text-sm mb-4">{item.description}</p>
                <button
                  class="bg-red-500 hover:bg-red-600 text-white font-bold py-2 px-4 rounded-full mr-2"
                  on:click={() => onDeleteHandler(item.id)}
                >
                  Delete
                </button>
                <button
                  class="bg-gray-500 hover:bg-gray-600 text-white font-bold py-2 px-4 rounded-full"
                  on:click={() => onEditHandler(item.id)}
                >
                  Edit
                </button>
              </div>
            </div>
          </div>
        {/each}
      </div>

      <div class="w-full md:w-1/2 px-2">
        <div class="bg-white rounded-lg shadow-md p-4">
          <form on:submit={onSubmitHandler}>
            <div class="mb-4">
              <input
                bind:value={product.name}
                type="text"
                placeholder="Product Name"
                class="shadow-sm appearance-none border rounded w-full py-2 px-3 text-gray-700 leading-tight focus:outline-none focus:shadow-outline"
              />
            </div>
            <div class="mb-4">
              <textarea
                bind:value={product.description}
                rows="3"
                placeholder="Product description"
                class="shadow-sm appearance-none border rounded w-full py-2 px-3 text-gray-700 leading-tight focus:outline-none focus:shadow-outline"
              ></textarea>
            </div>
            <div class="mb-4">
              <input
                bind:value={product.imageURL}
                type="url"
                placeholder="https://imagenweb.com"
                class="shadow-sm appearance-none border rounded w-full py-2 px-3 text-gray-700 leading-tight focus:outline-none focus:shadow-outline"
              />
            </div>
            <div class="mb-6">
              <select
                bind:value={product.category}
                class="shadow-sm appearance-none border rounded w-full py-2 px-3 text-gray-700 leading-tight focus:outline-none focus:shadow-outline"
              >
                <option value="" disabled selected>Select category</option>
                <option value="laptops">Laptops</option>
                <option value="peripherials">Peripherials</option>
                <option value="servers">Servers</option>
              </select>
            </div>
            <button
              class="w-full text-white font-bold py-2 px-4 rounded focus:outline-none focus:shadow-outline
              {isEditing
                ? 'bg-green-500 hover:bg-green-600'
                : 'bg-blue-500 hover:bg-blue-600'}"
              type="submit"
            >
              {#if isEditing}
                Update Product
              {:else}
                Save Product
              {/if}
            </button>
          </form>
        </div>
      </div>
    </div>
  </div>
</main>
