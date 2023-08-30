## 2023/08/30 - Week 02 & 03

### Feature concerned:
DevOps
|                        | Hours spent |
| ---------------------- | ----------- |
| **Learning/Research:** | 27          |
| **DevOps:**            | 4           |
| **Troubleshooting:**   | 5           |
| **Total Hours:**       | 36          |

### Summary:
- Watch different tutorial to get a feel.
- Try on simple tests.
- Research for my particular setup.
- Give up on setting up everything at once and focus and divided steps.
- Build my frontend containers (nginx/node), config network/volumes/hot reload on typescript.
- Troubleshooting.

### Challenges:
- Starting from scratch.
- Lots of question around networks, choice of images, mechanic etc.
- The project get messy with docker files.
- Need of linked volumes for a proper dev env.
- Configure hot reload and live compile.
- Shouldn't supposed to run processes in container as root for security
- Config correctly nginx and node
- Understand and make work a proxy with browser-sync and nginx in another container


### Solutions:
- Cutting my setup in smaller chunk. Instead of setting everything I focused on the frontend.
- I used my knowledge to setup other simpler environement for my online course to train me more on Docker.
- Lots of browsing and asking chatGPT.

### Unresolved Issues:
- Still can't properly run as non-root. Somehow it doesn't have the permission to run simple commands the many ways I tryed.
- I already make MariaDB and pure Java work with other project. But I still have python/php/springboot to make work and there inter-depence too.

### Future Considerations:
- My files are getting messy, I might need to reorganised everything. The problem is to take care of the scop of each build etc.
- Be more gentle when implementing new knowledge and try not to do multiple stuff at once.
- Otherwize, I think Docker will really help me in the long run.

### Reflection:
It took me way more time to get used to Docker and make it work properly with docker compose. I thought it was going to simplify my life after I discovered this devOps tool but it certainly needed some investement before it could bear fruit.


[Commmit: Working dev env frontend with for nginx & node](https://github.com/craftidev/DevCurriculum/commit/b65e58c4631b01cb36424b266e15a26917abf8cb)

[Back to Home](Home) | [Previous Entry](Before-I-start) | [Next Entry]()