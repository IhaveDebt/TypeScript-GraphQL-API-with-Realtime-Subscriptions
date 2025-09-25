import { ApolloServer } from "@apollo/server";
import { startStandaloneServer } from "@apollo/server/standalone";
import { makeExecutableSchema } from "@graphql-tools/schema";
import { PubSub } from "graphql-subscriptions";

interface Message {
    id: number;
    user: string;
    text: string;
}

let messages: Message[] = [];
let nextId = 1;
const pubsub = new PubSub();

const typeDefs = `
  type Message {
    id: ID!
    user: String!
    text: String!
  }

  type Query {
    messages: [Message!]
  }

  type Mutation {
    postMessage(user: String!, text: String!): Message!
  }

  type Subscription {
    newMessage: Message!
  }
`;

const resolvers = {
  Query: {
    messages: () => messages
  },
  Mutation: {
    postMessage: (_: any, { user, text }: { user: string; text: string }) => {
      const msg: Message = { id: nextId++, user, text };
      messages.push(msg);
      pubsub.publish("NEW_MESSAGE", { newMessage: msg });
      return msg;
    }
  },
  Subscription: {
    newMessage: {
      subscribe: () => pubsub.asyncIterator(["NEW_MESSAGE"])
    }
  }
};

const schema = makeExecutableSchema({ typeDefs, resolvers });

const server = new ApolloServer({ schema });

startStandaloneServer(server, { listen: { port: 4000 } }).then(() => {
  console.log("GraphQL Chat API running at http://localhost:4000/graphql");
});
