# Window functions

Most SQL databases offer window functions, which let you do stuff like this:

```
select u.Id, u.Name, count(*) over (partition by gm.GroupId) as NumberOfGroups
from Users u
left join UserGroupMaps gm on gm.UserId = u.Id
```

Currently Rezoom.SQL doesn't understand the "over" clause, nor does it
understand the effect on the result set compared to using a regular
aggregate function (in general using a window function doesn't change
the number of rows and doesn't impose limitations on which columns you
can select like a group-by would).

The reason we don't support these currently is that our SQL syntax is
based on that of SQLite, which also doesn't have window functions.

To implement the feature, let's compare PostgreSQL and T-SQL syntax
for window functions, see what they have in common and what (if
anything) is different, and pick whatever makes sense for both.

