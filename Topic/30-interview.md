# 🚀 Docker Interview Questions (Real-Time Troubleshooting) – Top 30

## 📌 Overview
This guide contains **30 real-world Docker troubleshooting interview questions with solutions**, focusing on:

- Debugging containers
- Performance issues
- Networking problems
- Production scenarios

---

## 🧠 1. Container is running but application is not accessible… why?

### Causes:
- Wrong port mapping
- App not listening on `0.0.0.0`
- Firewall issue

### Debug:
```bash
docker ps
docker logs <container>
```

### Fix:
```bash
docker run -p 8080:8080 image
```

---

## 🧠 2. Container exits immediately after start… why?

### Causes:
- Main process finished
- Wrong CMD/ENTRYPOINT

### Debug:
```bash
docker logs <container>
```

---

## 🧠 3. Docker build is very slow… why?

### Causes:
- No layer caching
- Large context

### Fix:
- Optimize Dockerfile
- Use `.dockerignore`

---

## 🧠 4. Changes not reflected after rebuild… why?

### Cause:
Docker cache

### Fix:
```bash
docker build --no-cache .
```

---

## 🧠 5. Container cannot connect to another container… why?

### Causes:
- Different networks
- Wrong service name

### Fix:
```bash
docker network ls
docker network inspect <network>
```

---

## 🧠 6. Container cannot access internet… why?

### Causes:
- DNS issue
- Network config

---

## 🧠 7. Port is exposed but not reachable… why?

### Causes:
- Port not mapped
- App binding issue

---

## 🧠 8. High CPU usage in container… why?

### Causes:
- Infinite loop
- Resource limits missing

---

## 🧠 9. Container running but logs are empty… why?

### Causes:
- Logging not configured
- App crash before logging

---

## 🧠 10. Disk space full due to Docker… why?

### Causes:
- Old images
- Unused containers

### Fix:
```bash
docker system prune
```

---

## 🧠 11. Permission denied inside container… why?

### Causes:
- Wrong user
- File permissions

---

## 🧠 12. Cannot pull image… why?

### Causes:
- Wrong image name
- Auth issue

---

## 🧠 13. Container works locally but fails in server… why?

### Causes:
- Environment differences
- Missing variables

---

## 🧠 14. ENV variable not working… why?

### Fix:
```bash
docker run -e KEY=value image
```

---

## 🧠 15. Volume not persisting data… why?

### Causes:
- Wrong mount path

---

## 🧠 16. Container restart loop… why?

### Causes:
- App crash
- Health check failure

---

## 🧠 17. Cannot access container via localhost… why?

### Causes:
- Port mapping missing
- Firewall

---

## 🧠 18. Multiple containers conflicting ports… why?

### Cause:
Same host port

---

## 🧠 19. Image size too large… why?

### Causes:
- Large base image
- Unnecessary files

---

## 🧠 20. Docker build fails… why?

### Causes:
- Syntax error
- Missing dependency

---

## 🧠 21. Container slow performance… why?

### Causes:
- Resource limits
- Disk I/O

---

## 🧠 22. Cannot connect to DB from container… why?

### Causes:
- Network issue
- Wrong host

---

## 🧠 23. Health check failing… why?

### Causes:
- Wrong endpoint
- Timing issue

---

## 🧠 24. Container crashes under load… why?

### Causes:
- Memory limit
- CPU throttling

---

## 🧠 25. Cannot remove container/image… why?

### Causes:
- In use
- Dependency

---

## 🧠 26. Docker daemon not starting… why?

### Causes:
- Service stopped
- Config issue

---

## 🧠 27. Container timezone mismatch… why?

### Fix:
Set TZ environment

---

## 🧠 28. Logs consuming disk… why?

### Cause:
No log rotation

---

## 🧠 29. DNS not resolving in container… why?

### Causes:
- DNS config issue

---

## 🧠 30. Container works but API returns 500… why?

### Causes:
- App issue
- Dependency failure

---

## 📌 Conclusion

Real Docker interviews focus on:
- Debugging mindset
- Understanding container lifecycle
- Networking and performance

---

## ⭐ Support

- Star ⭐ the repo  
- Share with others  
- Follow for more DevOps content  
