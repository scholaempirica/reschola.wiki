### making wave indices
```
d %>% group_by(token, child_id) %>% mutate(wave = seq_len(n()))
```