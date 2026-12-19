# Лабораторна робота №5

## PHP-код

```
 $tasks = [
        [
            'id' => 1,
            'title' => 'Виконати лабораторну роботу №5',
            'priority' => 'High',
            'isCompleted' => true
        ],

        [
            'id' => 2,
            'title' => 'Виконати лабораторну роботу №6',
            'priority' => 'Low',
            'isCompleted' => false
        ],

        [
            'id' => 3,
            'title' => 'Виконати лабораторну роботу №7',
            'priority' => 'Medium',
            'isCompleted' => false
        ],

        [
            'id' => 4,
            'title' => 'Виконати лабораторну роботу №8',
            'priority' => 'Medium',
            'isCompleted' => false
        ]
    ];


     <ul>
            <?php foreach ($tasks as $task): ?>
                <li class="<?= $task['isCompleted'] ? 'task-done' : 'task-pending' ?>">
                    <?= formatTitle($task['title']) ?> - Priority: <?= $task['priority'] ?>
                </li>
            <?php endforeach; ?>
        </ul>
```

![screenshot](screenshot.lab5.png)