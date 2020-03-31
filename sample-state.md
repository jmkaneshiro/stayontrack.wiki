```
{
    entities: {
        users: {
            12: {
                id: 12,
                username: 'theflash',
                email: 'theflash@mailinator.com',
                firstname: 'usain',
                lastname: 'bolt'
            }
        },
        projects: {
            1: {
                id: 1,
                title: 'Olympics Mobile App',
                description: 'Has a timer and list of recent times',
                project_owner_id: 12,
                initial_velocity: 10,
                velocity_strategy: 0
            }, 
            3: {
                title: 'Olympics Web App',
                description: null,
                project_owner_id: 3,
                initial_velocity: 10,
                velocity_strategy: 0 
            }
        },
        stories: {
            7: {
                id: 7,
                name: 'create stopwatch',
                type: 0,
                points: null,
                story_requester_id: 5,
                story_owner_id: 4,
                project_id: 12,
                story_state: 0,
                description: 'A user should be able to start and stop a stopwatch'
            },
            8: {
                id: 8,
                name: 'fix broken background image',
                type: 1,
                points: null,
                story_requester_id: 2,
                story_owner_id: 4,
                project_id: 12,
                story_state: 0,
                description: 'Background image has broken url'
            }
        },
        labels: {
            1: {
                id: 1,
                name: 'p0_fix_asap'
            },
            2: {
                id: 2,
                name: 'p1_fix_this_sprint'
            },
            3: {
                id: 3,
                name: 'p2_fix_this_quarter',
            5: {
                id: 5,
                name: 'stopwatch'
            },
            6: {
                id: 6,
                name: 'mvp1'
            }
        },
        users_projects: {
            1: {
                id: 1,
                member_id: 1,
                project_id: 3
            }, 
            3: {
                id: 3,
                member_id: 12,
                project_id: 1
            }
        },
        stories_users: {
            2: {
                id: 2,
                follower_id: 1,
                story_id: 7
            },
            3: { 
                id: 3,
                follower_id: 12,
                story_id: 7
            }
        },
        stories_labels {
            12: {
                id: 12,
                label_id: 5,
                story_id: 7
            },
            13: {
                id: 13,
                label_id: 6,
                story_id: 7
            },
            14: {
                id: 13,
                label_id: 1,
                story_id: 8
            }
        }
    }
}
```