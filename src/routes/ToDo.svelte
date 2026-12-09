
<script>
import {onMount} from 'svelte';
let newTask = $state('');
let toDoList = $state([]);
let storedList;

onMount(() => {
    let storedList = localStorage.getItem('storedList');
    if (storedList) {
    toDoList = JSON.parse(storedList);
    }
})

    function updateList() {
        return storedList = localStorage.setItem('storedList', JSON.stringify(toDoList));
    };

    function addItemToList(event) {
        
        event.preventDefault();

        toDoList = [...toDoList,
        
        {text: newTask, 
        isComplete: false

        }];

        newTask = "";
        updateList();
    };

    $inspect(toDoList);

    //remove the identified item from the list
    function removeItem(index) {
        toDoList.splice(index, 1);
        updateList();
    }

</script>



<div class="todoList">
<form onsubmit={addItemToList}>
    <input type="text" name="toDoItem" id="todo-item" placeholder = "Enter task here." bind:value={newTask}>
    <button type="submit">Add Task</button>
</form>
    <ul>
        {#each toDoList as taskInList, index}
            <li>
                <input type="checkbox" class="checkmark" bind:checked={taskInList.isComplete} onchange={updateList}>
                <span class:done={taskInList.isComplete}>{taskInList.text}</span>
                <button type="button" class="removeTask" onclick={()=> removeItem(index)}>x</button>
            </li>
         {/each}
    </ul>
    <div class="bottomPad"></div>
</div>

<style>


</style>